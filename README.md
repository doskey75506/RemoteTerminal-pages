# RemoteTerminal Pages

RemoteTerminal 的公开支持和隐私政策网站，提供中英文内容。

## 页面

- [首页](https://doskey75506.github.io/RemoteTerminal-pages/)
- [支持页](https://doskey75506.github.io/RemoteTerminal-pages/support.html)
- [隐私政策](https://doskey75506.github.io/RemoteTerminal-pages/privacy.html)

上述地址在启用 GitHub Pages 并部署完成后生效。

## 首次发布

1. 确保本仓库为 Public。
2. 将文件推送到 main 分支。
3. 在仓库 Settings → Pages 中，将 Source 设为 Deploy from a branch。
4. 选择 main 分支和 /(root)，点击 Save。
5. 等待 Pages 部署完成，打开支持页和隐私政策确认可公开访问。

在 App Store Connect 中，将 support.html 地址填入 Support URL，将 privacy.html 地址填入 Privacy Policy URL。

## 更新

修改 HTML 文件后提交并推送到 main。GitHub Pages 会重新部署。

页面使用静态 HTML 和内联样式，无需安装依赖或运行构建工具。.nojekyll 让 GitHub Pages 直接发布静态文件。
