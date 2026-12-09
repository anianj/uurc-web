# UU Remote Web

[English](README.md)

UU 远程网页主控端。

## 功能

- 短信登录
- 登录态导入导出
- 设备列表
- 远控会话
- 账号管理
- 本地 UU API 和信令网关

## Docker

```bash
docker run -d \
  --name uurc-web \
  -p 8787:8787 \
  iola1999/uurc-web:latest
```

或者：

```bash
curl -O https://raw.githubusercontent.com/iola1999/uurc-web/main/compose.yml
docker compose up -d
```

### HTTPS

浏览器只允许 `localhost` 或 HTTPS 页面访问剪贴板。用自己的证书开启 HTTPS：把 `fullchain.pem` 和 `privkey.pem` 放进一个目录，然后执行：

```bash
UURC_TLS_CERT_DIR=/path/to/certs \
  docker compose -f compose.yml -f compose.https.yml up -d --build
```

之后通过 `https://<你的域名>:8787` 访问（端口可用 `UURC_HTTPS_PORT` 修改），HTTP 改为只监听 `127.0.0.1:18787`（`UURC_HTTP_PORT`）。

## Cloudflare

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/iola1999/uurc-web)

支持 Cloudflare Worker + Durable Object 部署。

```bash
npx wrangler login
npm run deploy:cloudflare
```

部署要求和注意事项见 [cloudflare/README.zh-CN.md](cloudflare/README.zh-CN.md)。

## 开发

```bash
npm install
npm run dev
```

```bash
npm test
npm run build
docker build -t iola1999/uurc-web:local .
```

## 致谢

Cloudflare 部署架构参考并致谢 [AssppWeb](https://github.com/Lakr233/AssppWeb)，尤其是 Cloudflare 部署入口体验，以及本地网关 / relay 的架构思路。

## 许可证

MIT
