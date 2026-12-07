# my-site

托管在 GitHub Pages 上的静态站点。

- 访问地址：https://mtn-dhp.github.io/my-site/
- 发布来源：`main` 分支的 `/docs` 目录
- 本地预览：直接双击 `docs/index.html`，或在本目录执行 `python -m http.server -d docs 8080`

## 目录结构

```
docs/
  index.html          首页
  resume.html         在线简历（单文件，样式与脚本全部内联）
  404.html            未找到页面
  .nojekyll           跳过 Jekyll 处理，保留下划线开头的文件
  assets/style.css    样式
```

## 更新站点

```bash
git add -A
git commit -m "更新站点内容"
git push
```

推送后 GitHub Pages 会自动重新发布，通常 1–2 分钟内生效。
