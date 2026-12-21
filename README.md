# homecard

胡图图的静态个人主页 / 导航卡。单个 `index.html`，内嵌 CSS，无外部字体、无 CDN 依赖，完全离线可用。

## 预览

直接用浏览器打开 `index.html` 即可，或起一个本地静态服务：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 部署

纯静态页面，任意能托管 HTML 的地方都能部署：

### GitHub Pages

1. 将仓库推送到 GitHub；
2. 仓库设置 → Pages → Source 选择 `main` 分支根目录；
3. 访问 `https://<用户名>.github.io/homecard/`。

### 任意静态托管

把 `index.html` 上传到任意静态托管即可（对象存储静态网站、Nginx、Caddy、Netlify、Vercel 等）。

### Cloudflare Tunnel 子域名接入示例

在自托管机器上通过 Cloudflare Tunnel 将页面接入自有域名（如 `hutushen.dpdns.org` 的子域名）：

```bash
# 安装 cloudflared 后创建隧道
cloudflared tunnel create homecard

# 配置 ingress（~/.cloudflared/config.yml）
# tunnel: homecard
# credentials-file: /root/.cloudflared/<隧道ID>.json
# ingress:
#   - hostname: home.hutushen.dpdns.org
#     service: http://localhost:8000
#   - service: http_status:404

cloudflared tunnel route dns homecard home.hutushen.dpdns.org
cloudflared tunnel run homecard
```

之后访问 `https://home.hutushen.dpdns.org` 即可。

## License

MIT © 2026 hutututu008
