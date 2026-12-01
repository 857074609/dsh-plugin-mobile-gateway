# 公网配对入口（固定 wss:// 地址）

默认配对走「局域网直连」，二维码里的 `publicUrl` 是本机内网地址 `ws://<局域网 IP>:3081/ws/mobile`，手机离开该 Wi-Fi 就连不上。本功能允许把配对默认入口固定成一条公网 `wss://` 地址，扫码直接走公网，同时保留局域网入口作备用。

## 一、行为

| 场景 | 行为 |
|---|---|
| 已配置固定公网入口 | 「连接与配对 → 连接方案」默认选中「公网直连」，配对地址自动填入该地址；`GET /mgw/status` 的 `pairingUrl` 返回该地址，`pairingRoute` 为 `public` |
| 生成二维码 | `POST /mgw/pair` 未显式传地址时使用固定入口；载荷中 `publicUrl` 与 `endpoints[0]` 都是它 |
| 未配置固定入口 | 下拉框不出现「公网直连」，行为与旧版本一致（回到局域网 / Tailscale / Cloudflare / 手动地址） |
| 固定入口不可用（协议或主机不合法） | 启动不失败，只写一行日志并忽略；`pairingRoute` 回落到旧逻辑 |
| 路由为 `public` 但入口为空 | `POST /mgw/pair` 返回 `409`（`no public pairing entry is configured for this gateway`），不再静默回落到请求 Host |

`pairingUrl` 与 `publicUrl` 的区别：`publicUrl` 会被 Cloudflare Quick Tunnel 临时地址覆盖，`pairingUrl` 永远是配置里那条固定地址，Quick Tunnel 重启不会改变它。

## 二、配置

优先级：`publicUrl` > `publicUrlFile` 的第一条非注释行。

```yaml
- id: mobile-gateway
  config:
    publicUrl: wss://gw.example.com:8888/ws/mobile
    # 或沿用文件（默认 /etc/dsh-mobile-gateway/public-url）：
    # publicUrlFile: /etc/dsh-mobile-gateway/public-url
```

`publicUrlFile` 内容示例：

```
# Managed by hand
wss://gw.example.com:8888/ws/mobile
```

写入后重启 DSH Web。若状态里 `pairingRoute` 仍是 `lan`（旧版本保存过选择），在面板里选一次「公网直连」即可持久化；落盘位置是 `<deviceFile>.gateway.json` 的 `pairingRoute`。

## 三、反向代理要求

只放行 `/{wsPath}`（默认 `/ws/mobile`），其余路径一律 404，避免把 `/mgw` 管理面和 WebUI 暴露到公网。

| 项 | 值 |
|---|---|
| 后端 | `http://127.0.0.1:3080`（DSH Web 端口；**不要用 3081**） |
| 路径 | 精确 `/ws/mobile`，拒绝带 query 的请求 |
| WebSocket | 透传 `Upgrade` / `Connection: upgrade` |
| `Host` | 改写为 `127.0.0.1:3080` |
| 超时 | 读/写 ≥ 3600s，关闭响应缓冲 |

为什么不能转发到 3081：`lib/index.mjs` 的局域网监听器用 `isAllowedMobileSource()` 只接受私网来源地址，公网转发进来的来源会被 `403` 拒绝。3080 上的升级路由不校验来源，靠设备凭证鉴权。

nginx 等价片段（与插件自带 `helper/dsh_mobile_gateway_helper.py` 生成的 TLS 段同构，只是端口与域名不同）：

```nginx
server {
    listen 8888 ssl;
    server_name gw.example.com;
    ssl_certificate     /path/fullchain.pem;
    ssl_certificate_key /path/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    server_tokens off;
    access_log off;

    location = /ws/mobile {
        if ($args != "") { return 404; }
        proxy_pass http://127.0.0.1:3080;
        proxy_http_version 1.1;
        proxy_set_header Host 127.0.0.1:3080;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Forwarded-Proto https;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_buffering off;
    }
    location / { return 404; }
}
```

## 四、验证

1. 本机探测（复用插件自身的判定逻辑：DNS → TLS → 路由 → 鉴权）：

   ```bash
   node tools/probe-public-endpoint.mjs wss://gw.example.com:8888/ws/mobile
   ```

   期望 `state: "reachable"`。`route-error` 表示反代没有把 `/ws/mobile` 指到网关（常见是 404 页面、指到了 3081、或路径带了 query）；`tls-error` 是证书问题；`dns-error` 是本机解析失败。

2. 关闭手机 Wi-Fi，用蜂窝网络扫码，配对成功后 `GET /mgw/status` 的 `connectedClients` 应为 1。
3. 反向确认管理面没有暴露：`https://gw.example.com:8888/mgw/status` 应返回 404。

## 五、排错

| 现象 | 原因 |
|---|---|
| 扫码后连不上，探测是 `route-error` 且页面不是网关的 JSON | 反代规则没命中该路径，或后端指到了 3081 |
| 探测 `tls-error` | 证书域名不匹配、过期，或中间设备改写了 TLS |
| 面板没有「公网直连」选项 | `pairingUrl` 为空：配置未生效、文件不可读，或值不是合法 `wss://`；看日志里的 `unusable public pairing entry` |
| 选完「公网直连」重启后回到「局域网直连」 | 选择没写入 `<deviceFile>.gateway.json`；确认 DSH 对该文件有写权限 |
| 手机在外网仍失败但探测 `reachable` | 运营商/公共 Wi-Fi 屏蔽了该端口，或手机侧代理拦截了 wss |
