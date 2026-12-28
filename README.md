# md-reader

单文件 Markdown 阅读器：下载 `md-reader.html`，双击打开，把 `.md` 文件拖进去（或点「选文件」）就能读。

- Mermaid 图（flowchart / sequence / class / state / gantt / pie / mindmap / timeline 等）直接渲染成 SVG
- 表格默认铺开：按内容宽度展开，窄屏时表格内部横向滚动，不挤压列
- 全部内联（marked 15 + mermaid 11），离线可用，不依赖 CDN 和网络
- 无暗色模式、无多余按钮，保持简单

## 用法

1. 下载 [`md-reader.html`](md-reader.html)（约 3.6 MB，因为内联了 mermaid）
2. 双击用浏览器打开
3. 把 `.md` 文件拖进页面，或点击「选文件」

也可以直接在 GitHub 页面点 `md-reader.html` → Raw 然后另存，但更推荐下面的 curl：

```bash
curl -LO https://raw.githubusercontent.com/Mike1917/md-reader/main/md-reader.html
```

## 说明

- 打开后标题会自动取文档第一个 `h1`
- Mermaid 代码块渲染失败时，页面上会显示错误详情，其余内容照常显示
- 文件以 UTF-8 读取

## License

MIT
