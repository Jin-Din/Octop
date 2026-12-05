# Octop 反向代理（nginx）部署说明

把 Octop（默认 `127.0.0.1:8088`）通过 nginx 反向代理对外暴露。代理只做透传，
**不需要改动 Octop 的任何代码或配置**。部署后用 `http://<服务器IP>` 访问（`<服务器IP>` 替换为实际主机地址或域名）。

## 文件清单

| 文件 | 用途 |
|---|---|
| `octop.conf` | HTTP 根路径反代，生产可直接使用（同机部署） |
| `octop.ssl.conf.example` | HTTPS 示例（TLS 在 nginx 终止），需自备证书并改域名 |

## 硬性约束（来自 Octop 代码与文档，违反会出故障）

1. **必须同机部署**：Octop 的 LDAP/登录限流只在直连对端是环回地址时才采信
   `X-Forwarded-For`（见 `docs/ldap.md`、`src/octop/infra/auth/ldap/throttle.py`）。
   nginx 与 Octop 异机时，所有用户会被当成同一个来源 IP，共享限流额度。
2. **只能根路径或独立子域名，不能挂子路径**（如 `/octop/`）：仪表盘是根路径 SPA，
   前端请求全部使用绝对路径 `/api/...`，Vite 构建 `base` 为默认 `/`
   （见 `src/octop/api/app.py` 的 SPA fallback、`dashboard/vite.config.ts`）。
3. **必须放行 WebSocket 与 SSE**：聊天/通知/bridge 走 WebSocket
   （`/api/agents/{id}/chat/ws`、`/api/notifications/ws`、`/api/bridge/.../ws`），
   流式对话走 SSE（`text/event-stream`）。配置中已含 `Upgrade`/`Connection` 透传、
   `proxy_buffering off` 和 3600s 读写超时。
4. **上传体积**：Octop `max_upload_mb` 默认 100MB，nginx 默认只允许 1MB，
   配置中已设 `client_max_body_size 100m`；调整任一侧时两侧要对齐。

## 部署步骤（同机 HTTP）

前置：Octop 已在本机以默认参数运行（监听 `127.0.0.1:8088`），nginx 已安装。

```bash
sudo cp deploy/nginx/octop.conf /etc/nginx/conf.d/octop.conf
sudo nginx -t
sudo nginx -s reload
```

若 nginx 主配置或其他 conf 已定义过 `map $http_upgrade $connection_upgrade`，
删除本文件中的 `map` 块后再 reload（同一 `http {}` 内重复定义会报 `duplicate map`）。

防火墙放行 80 端口；**8088 无需对公网开放**，只保留本机环回访问即可。

## 验证

```bash
curl http://<服务器IP>/api/health        # 期望返回 users_loaded:1
curl http://<服务器IP>/api/setup/status  # 期望返回 setup_required:false
```

浏览器打开 `http://<服务器IP>`：

- 仪表盘正常加载、可登录；
- 发起一次对话，流式输出不卡顿、不被 504 切断；
- F12 → Network → WS，确认 `chat/ws`、`notifications/ws` 状态为
  `101 Switching Protocols`；
- 上传一个 >1MB 的附件，确认不返回 413。

## 客户端如何填写代理后的地址

- **浏览器**：直接访问 `http://<服务器IP>`。
- **桌面端**：在 `desktop-settings.json` 的 `serverURL`（或环境变量
  `OCTOP_DESKTOP_URL`）填写 `http://<服务器IP>`（不带尾斜杠）。
  URL 校验仅接受 http/https，会自动补全协议并去除尾斜杠；健康检查走
  `{基址}/api/health`，与直连 8088 无差异。
- **启用 HTTPS 后**：浏览器与桌面端都必须使用 `https://` 地址，不能再混用 http。

## 启用 HTTPS（可选，需要域名）

```bash
sudo cp deploy/nginx/octop.ssl.conf.example /etc/nginx/conf.d/octop.conf
# 编辑文件：替换 server_name、证书路径；确认只保留一个 $connection_upgrade 的 map
sudo nginx -t && sudo nginx -s reload
```

`X-Forwarded-Proto https` 已在示例中设置，Octop 据此识别外层协议。
证书可使用机构签发证书，或在有公网域名时用 certbot 签发 Let's Encrypt 证书。

## 异机部署（不推荐，仅限流副作用可接受时）

若 nginx 与 Octop 不在同一台机器：

1. Octop 侧设置环境变量 `OCTOP_BIND_HOST=0.0.0.0` 后重启，使其监听内网地址
   （`OCTOP_PORT` 可改端口，见 `src/octop/config.py`）；
2. nginx 配置中 `proxy_pass` 改为 `http://<服务器IP>:8088`；
3. Octop 主机防火墙仅对 nginx 所在机器开放 8088，不要对公网开放；
4. 知悉并接受登录限流按 nginx 来源 IP 统一计数的副作用。
