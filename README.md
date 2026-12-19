<img width="1354" height="899" alt="PixPin_2026-12-19_19-53-16" src="https://github.com/user-attachments/assets/e2efda21-1fda-40d7-ae69-d18e3a678d52" /><div align="center">

<img src="frontend-dist/static/media/logo.png" width="120" alt="ImgBed 图标">

# ImgBed - 云图床

个人图床 / 文件托管，部署在 Cloudflare Pages 上。上传图片后马上生成可直接使用的链接，方便发论坛、写博客、贴到自己的网站。

![PixPin_2026-12-19_19-50-03.png](https://tuchuang.151819.xyz/file/1797680970545_PixPin_2026-12-19_19-50-03.png)

![PixPin_2026-12-19_19-53-16.png](https://tuchuang.151819.xyz/file/1797681176403_PixPin_2026-12-19_19-53-16.png)

![PixPin_2026-12-19_19-54-10.png](https://tuchuang.151819.xyz/file/1797681224764_PixPin_2026-12-19_19-54-10.png)

<img width="1360" height="829" alt="PixPin_2026-12-19_19-51-59" src="https://github.com/user-attachments/assets/07e80821-2e27-42c7-9da9-e0f165501170" />


---

## 功能

- **上传**：拖拽、点击、粘贴三种方式上传；顶栏可切换自动模式、上传目录、目录树、粘贴上传和上传设置。
- **四行链接全部展开**：上传成功后，URL、MarkDown、HTML、BBCode 四种链接马上全部显示，一条一行、完整换行，不用滑动就能看全，每行都能单独复制。
- **历史记录**：默认列表模式显示，左上角有「返回首页」按钮；点行展开四行链接；删除记录时连服务器上的原文件一起删（删前有确认）。
- **我的相册**：按分组存图，可新建、改名、删除分组，上传时选择存入哪个分组，图片可以换分组，也可按分组批量下载。
- **生成长图**：两种拼法互不混用——主面板针对自由上传的多张图片拼长图；相册里针对每个分组内的照片，可自由勾选、添加、移除后再拼。均为纵向拼接，可预览并下载 PNG。
- **原尺寸保存与下载**：上传保存尺寸默认「原尺寸 · 无压缩」，保留照片原画质；下载也可选择原尺寸或缩放尺寸。
- **配色**：四套配色方案可切换（松石专业、雾蓝暗色、暖纸极简、紫夜暗色），另有自定义主题色设置，可分别调整主题色、左栏颜色和页面底色。
- **直接进入**：打开网站直接进入应用，不再显示启动加载页。

## 链接格式怎么选

上传后生成的四行链接，用在不同地方选不同的行：

| 格式 | 用在哪里 |
| --- | --- |
| URL | 纯图片地址，单独打开看图，或贴到会自动识别图片的地方 |
| MarkDown | GitHub、博客，以及 NodeSeek 等支持 Markdown 的论坛 |
| HTML | 自己的网站、能贴 HTML 的网页 |
| BBCode | Discuz 等老论坛 |

> 注意：NodeSeek 不支持 BBCode，要用 MarkDown 那一行；Discuz 类老论坛才用 BBCode。

## 存储与接口

后端支持多种存储渠道，可在后台配置：

- Telegram
- Discord
- Cloudflare R2
- S3 兼容存储
- Hugging Face
- WebDAV

同时提供 RESTful API 和 WebDAV 接口，方便其他工具接入上传和管理文件。

## 部署（Cloudflare Pages）

本项目实际使用的部署方式：

1. Cloudflare Pages 连接本 GitHub 仓库。
2. 构建设置：
   - 框架预设：无
   - 构建命令：`npm install`
   - 构建输出目录：`frontend-dist`
   - 根目录：留空
   - 生产分支：`main`
3. 合并 Pull Request 到 `main` 后，Pages 会自动部署到 Production，绑定域名随之更新。
4. 其他分支只会生成 Preview 预览地址，不会影响绑定域名；绑定域名只跟 Production（`main`）走。

## 注意事项

- 后台如果配置了 `siteTitle`、`logoUrl`、`siteIcon`、`ownerName` 等旧值，会覆盖前端默认的标题和图标；换图标或改名时记得同步改后台配置，或清空后使用前端默认。
- 上传的文件格式、单文件大小、单次个数等限制，以后台实际配置为准。

## 协议

本项目基于开源项目二次开发，遵循仓库 [LICENSE](LICENSE)。
