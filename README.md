# 鸠喵工坊 · GitHub Pages 镜像

个人导航站「鸠喵工坊」的可搜索镜像，主站托管在豆包应用平台（app_17kuv4v5k2c）。

- 站点：https://fzzs55645.github.io/jiumiao-workshop/
- 内容来源：构建时从主站抓取 `index.html`，保证两边一致
- 更新方式：推送到 `main` 分支或手动运行 `jiumiao-pages` 工作流
- 下载项全部指向平台持久直链，仓库不存放大文件
- 访问人数：每 3 秒轮询一次（主站 2026-12-14 22:20 调整；22:23 追加防请求堆积闸门）
- 设置面板开关与强调色已补 `role="switch"` / `aria-checked` / `aria-label`（2026-12-15 08:40）
- 留言板已改为 GitHub Issues：页面匿名读取本仓库的 Issues，发布时跳 GitHub 新建 Issue 并预填标题/正文（2026-12-16 08:19，含留言框 aria-label）
