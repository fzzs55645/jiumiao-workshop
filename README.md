# 鸠喵工坊 · GitHub Pages 镜像

个人导航站「鸠喵工坊」的可搜索镜像，主站托管在豆包应用平台（app_17kuv4v5k2c）。

- 站点：https://fzzs55645.github.io/jiumiao-workshop/
- 内容来源：构建时从主站抓取 `index.html`，保证两边一致
- 更新方式：推送到 `main` 分支或手动运行 `jiumiao-pages` 工作流
- 下载项全部指向平台持久直链，仓库不存放大文件
- 访问人数：轮询计数服务，页面侧带防请求堆积闸门
- 设置面板开关与强调色已补 `role="switch"` / `aria-checked` / `aria-label`（2026-12-15 08:40）
- 留言板已改为 Twikoo：前端 Twikoo 2.0.20（npmmirror CDN），云函数部署在 Netlify（jiumiao-twikoo.netlify.app），数据存 MongoDB Atlas（2026-12-16 09:24）
- 评论框只留昵称、昵称不允许重复：Atlas config 设 DISPLAYED_FIELDS/REQUIRED_FIELDS=nick，云函数用 nick_claim 集合认领昵称（2026-12-16 09:45）
- 留言板顶部加了固定置顶条（静态 HTML，随页面发布，2026-12-16 09:50）
- 镜像构建会抹掉豆包注入的 `<base>`，站内锚点不再跳到 /app/... 404（2026-12-16 09:58）
- 新增「下载请求」计数：首屏统计 +2 秒轮询，点 #dl 里的直链卡片即上报；后台「数据」面板可查看并清零，接口 `/.netlify/functions/dl`（2026-12-16 10:08）
- 下载区新增 2 张微PE ISO 卡片：WePE_64_V2.3.iso、WePE_64_V2.3_RAMOS_VC.iso，均指向 media.doubao.com 持久直链（2026-12-16 10:55）
- 下载区新增「呼叫手机 工具包」卡片（呼叫手机.7z，5.7 MB，鸠喵自制，2026-12-16 11:00）
- UI 改版为应用式侧边栏布局：左侧导航（总览/下载仓库/逛一逛分组/扩展与互动分组/底部主题切换·关于·偏好设置）+ 右侧内容区 + 移动端抽屉；新增浅/深色一键切换；原有 9 栏目 33 下载卡全部保留（2026-12-16 11:20）
- 下载区新增「ClassSoftwareHub」卡片（Install-dv1.2.4.exe，73.6 MB，已标注 B站其他 UP 主作品，非本站自制，2026-12-16 11:20）
- 深色模式选中项文字对比度微调为 #cdd7ff（2026-12-16 11:21）
