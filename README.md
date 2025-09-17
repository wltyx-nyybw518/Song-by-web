# MyWeb2 实验项目

这是一个简单的静态网站，包含 `index.html`、`jishuyaoqiu.html`、`news.html` 和 `images/` 目录。

部署选项：

- GitHub Pages（推荐）：把本项目推到 GitHub 仓库，启用 GitHub Pages。已包含 GitHub Actions 工作流（`.github/workflows/deploy.yml`）用于自动部署到 `gh-pages` 分支。
- Netlify / Vercel：这些静态主机也支持直接从仓库自动部署。

部署前检查：

1. 确保 `images/` 文件夹中的图片路径在 HTML 中是相对路径（例如 `images/gou.jpg`）。
2. 注意文件名大小写（服务器通常区分大小写）。

快速开始（PowerShell）：

```powershell
git init
git add .
git commit -m "init site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后在 GitHub 仓库页面中打开 Settings → Pages（或等待 Actions 自动把内容发布到 `gh-pages` 分支）。

常见问题：如果图片无法显示，检查 HTML 中的 `src` 是否和 `images/` 中的文件名、路径、大小写一致。
