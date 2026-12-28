# md-reader

单文件 Markdown 阅读器：下载 `md-reader.html`，双击打开，把 `.md` 文件拖进去（或点「选文件」）就能读。

- Mermaid 图（flowchart / sequence / class / state / gantt / pie / mindmap / timeline 等）直接渲染成 SVG
- 表格按内容宽度铺开，超出时在表格内部横向滚动，不挤压列
- 左侧目录（h1–h4，可点跳转，可收起）
- 编辑模式：左源码右预览，输入防抖实时更新，Mermaid 有缓存不重复渲染
- 自动记忆每个文件的阅读位置（`localStorage`，按滚动比例存，改窗口大小也能回原位）
- 全部内联（marked 15 + mermaid 11），离线可用，不依赖 CDN
- 桌面端，无暗色模式

## 用法

1. 下载 [`md-reader.html`](md-reader.html)（约 3.6 MB，因为内联了 mermaid）
2. 双击用浏览器打开
3. 把 `.md` 文件拖进页面，或点击「选文件」

```bash
curl -LO https://raw.githubusercontent.com/Mike1917/md-reader/master/md-reader.html
```

## 按钮

- **目录**：显示/隐藏左侧目录
- **编辑**：进入左右分屏，编辑时右侧实时预览
- **预览**：退出编辑，回到整页阅读
- **保存**：把当前内容另存为 `.md`（编辑中存编辑框内容，否则存原文）

## 说明

- 打开后标题会自动取文档第一个 `h1`
- Mermaid 失败时错误直接显示在对应位置，其余内容照常显示
- 文件以 UTF-8 读取
- 阅读位置按「文件名」记在浏览器本地，换浏览器/换文件名不会带过去

## License

MIT
