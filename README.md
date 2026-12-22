**简体中文** | [English](README.en.md)

<h1 align="center">听澜 · Tidelore Pro</h1>

<p align="center">一套可以搭在自己服务器上的社区论坛。电脑和手机，打开同一个网址就能用。</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Fontaris/Tidelore/main/showcase/tidelore-pro.mp4"><b>下载演示视频 · 00:58</b></a>　·　<a href="GALLERY.md">看八张原图</a>　·　<a href="#一篇帖子是怎么发出去的">技术架构</a>　·　<a href="#交付与价格">交付与价格</a>　·　<a href="#联系我">联系我</a>
</p>

<p align="center">
  <a href="showcase/01-overview.png"><img src="previews/01-overview.webp" width="32%" alt="听澜论坛首页、手机阅读页和后台趋势"></a>
  <a href="showcase/03-editor.png"><img src="previews/03-editor.webp" width="32%" alt="给帖子加上日落照片和散步路线，发布前预览"></a>
  <a href="showcase/04-replies.png"><img src="previews/04-replies.webp" width="32%" alt="在评论里回一幅水彩，附上配色笔记"></a>
</p>

演示里有个帖子，叫《日落前六分钟，湖面来了一艘白帆》。

楼主贴了张照片，顺手把湖边的散步路线也传了上来。往下翻，有人照着这张照片画了幅水彩，回在评论里，还附了一份配色笔记。

我喜欢论坛里这种来回。哪怕过了几个月，新来的朋友翻到那一层，还是能沿着同一条路去拍照，回来再试试那几种颜色。

这也是为什么我把上传文件的入口放进了评论区。**楼主能发图和附件，回帖的人也能。**

[下载视频看完整过程](https://raw.githubusercontent.com/Fontaris/Tidelore/main/showcase/tidelore-pro.mp4)（MP4，约 30 MB）。从第 9 秒开始写帖，第 23 秒能看到回图，第 41 秒切到管理后台。演示中的账号、帖子和统计数字都是示例。

## 逛社区

<p align="center">
  <a href="showcase/02-topics.png"><img src="previews/02-topics.webp" width="32%" alt="发现版块和关注话题"></a>
  <a href="showcase/05-questions.png"><img src="previews/05-questions.webp" width="32%" alt="在社区问答里查看已采纳的回答"></a>
  <a href="showcase/06-profile.png"><img src="previews/06-profile.webp" width="32%" alt="作者的公开主页和自己的个人工作区"></a>
</p>

喜欢拍日落，可以关注「落日收集」这个话题。想弄明白天空和水面怎样才能同时保留细节，可以去问答区提问，试过之后把最有用的一条回答标成已采纳。要是喜欢回答问题的那位作者，点头像就能接着读他写过的帖子。

用手机读长帖时，顶部只留返回键和标题，底部导航收起来。写到一半有事要走，照片和附件可以跟着草稿一起存。回到「我的」就能接着写。别人点你的头像，看到的是公开主页。即使你是管理员，也可以像普通用户一样先看自己的帖子，需要管站时再进后台。

## 自己办一个站

<p align="center">
  <a href="showcase/07-admin.png"><img src="previews/07-admin.webp" width="43%" alt="后台的社区趋势、内容构成和站点品牌预览"></a>
  <a href="showcase/08-delivery.png"><img src="previews/08-delivery.webp" width="43%" alt="Pro 版的源码、文档、部署与答疑"></a>
</p>

视频最后，我把站名换成了「白帆摄影社」。输入名字和标语时，右侧可以直接看效果。站点图标、浏览器标签页和主题色也能在后台调整，换品牌不用重新编译前端。

这周只多了三篇帖子，社区就变冷清了吗？也许一篇老帖底下刚好聊了几十层。后台可以把发帖量和评论量拆开看，切到最近 7 天、30 天或 90 天，再对照热门帖子看大家聊了什么。

## 一篇帖子是怎么发出去的

论坛和管理后台共用一个域名，都用 React 19 和 TypeScript 编写，分开构建。**论坛用 React Router 做服务端渲染，管理后台是挂在 `/admin/` 下的单页应用**。Node.js 负责分发页面和转发接口请求，发布规则、版块权限和附件归属由 Go 服务处理。

```mermaid
flowchart TD
    A["浏览器"] --> B["Node.js 网关"]
    B -->|"论坛页面"| C["论坛 SSR"]
    B -->|"/admin/"| D["后台 SPA"]
    B -->|"接口与文件请求"| E["Go · Gin"]
    E --> F[("PostgreSQL")]
    E --> G[("Redis")]
    E --> H["附件目录"]
```

比如那篇日落帖，今晚先存草稿，明天再发布，沿用的还是同一个编号。发布时，服务端把正文、话题和附件引用放进同一个数据库事务里。中途有一步没写成，之前的草稿还在。楼下那份配色笔记则跟着回复走，和楼主的路线文件分开管理。

我把这条流程里几个容易改错的地方写进了 [架构笔记](ARCHITECTURE.md)，包括编辑器怎么处理连续点击、为什么上传成功和发布成功是两件事，以及搬站时要一起带走哪些数据。

## 交付与价格

只提供 **Tidelore Pro**。首发价 **3299 元**，首发结束后常规价 **3999 元**。

- 论坛前台、管理后台、Node.js 网关和 Go 后端的完整源码，附构建、部署和验收文档。
- 在你准备的 Linux x86_64 服务器上部署，配好站点，和你一起验收，提供 **7 天技术答疑**。
- 听澜自有源码的使用范围不限，可以商用、二次开发、部署多个独立站点。独立版运行无需连接授权中心。第三方组件沿用各自许可。

交付时，可以先用手机发个带附件的帖子，再换一个普通账号回图，最后回到电脑上下载两份文件。这样一趟走下来，写入、读取、权限和文件存储都实际用到了。

这个公开仓库只放演示资料和架构说明，完整源码随订单交付。服务器、域名由你准备。需要我部署几个站、是否要迁移旧数据或定制功能，提前说好。

## 联系我

我是 **Fontaris**。来信告诉我你想办一个什么样的社区、现在有没有服务器就好。

[给我发邮件](mailto:fontarisx@gmail.com?subject=Tidelore%20Pro)　·　QQ / 微信 `61553868`　·　[我的另一个项目 LinkIM](https://github.com/Fontaris/LinkIM)

[下载离线演示包](https://github.com/Fontaris/Tidelore/archive/refs/heads/main.zip) · 解压后打开 `showcase/index.html`，就能在浏览器里看视频和原图。
