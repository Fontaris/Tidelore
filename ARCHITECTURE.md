**简体中文** | [English](ARCHITECTURE.en.md)

[听澜首页](README.md) / 架构笔记

# 从一篇带附件的草稿说起

如果你准备接手听澜做二次开发，我建议先试一件小事。给帖子加一张图和两份文档，存进草稿箱。关掉页面再打开，删掉其中一份文档，点发布。最后用另一个账号打开这篇帖子，看看它能下载什么。

这个例子会经过编辑器、网关、Go 服务和存储，能把几个工程的边界串起来。下文对应 **Tidelore Pro 1.0.8 独立版**，文件路径都以交付包中的 `Tidelore-Pro/` 为起点。

## 一个域名，两个前端

浏览器最先访问的是 `frontend/server.mjs`。它是整个站点的 HTTP 入口。论坛和后台各有一份 React Router 构建配置，分别输出到不同的目录。

| 打开的地址 | 谁来处理 | 代码从哪里看 |
| --- | --- | --- |
| 首页、帖子详情、作者主页 | 论坛使用 React 19 和 TypeScript，React Router 在服务端渲染页面 | `frontend/react-router.config.ts`、`frontend/src/forum-app/` |
| `/admin/` 及其子页面 | 网关返回管理端静态资源和单页应用入口，由浏览器切换页面 | `frontend/admin/react-router.config.ts`、`frontend/admin/app/` |
| `/api/`、`/uploads/`、`/store/` | 网关转到 Go 服务，API 路由由 Gin 处理 | `frontend/server.mjs`、`backend/internal/handler/` |

这对改界面很实用。比如你只想给帖子详情加一个阅读目录，可以从 `frontend/src/pages/posts/detail/` 入手。想改后台首页的趋势图，则直接去 `frontend/src/features/admin/components/insights/`。两个入口可以共用前端组件，构建产物仍然分开。

## 存草稿和点发布有什么区别

编辑器的表单状态由 `frontend/src/pages/posts/new/useNewPostForm.ts` 管理。点「存草稿」时，表单临时把这次提交标记成草稿，结束后恢复原来的发布方式。万一保存失败，下次点「发布」仍然按原来的选择执行。

`frontend/src/features/post/publication.ts` 负责组装正文、封面和附件编号。同一个编辑器上一次写请求还没结束时，连续点击只会发出一次提交。请求结束就允许重试。这个保护的范围是当前编辑器，两个浏览器同时操作同一份草稿时，仍要由服务端决定能否更新。

```mermaid
sequenceDiagram
    participant U as 编辑器
    participant S as Go 发布服务
    participant P as PostgreSQL
    U->>S: 提交草稿编号、正文、话题与附件编号
    S->>P: 开启事务，核对发布权限并锁定草稿
    alt 仍是当前作者可以发布的草稿
        S->>P: 更新原记录和话题，核对并同步附件引用
        alt 全部写入成功
            S->>P: 提交事务
            S-->>U: 返回帖子编号和审核状态
        else 某项写入失败
            S->>P: 回滚本次修改
            S-->>U: 返回错误，保留原草稿
        end
    else 草稿状态或归属已变化
        S->>P: 结束事务，不发布
        S-->>U: 返回错误
    end
```

我会先看 `backend/internal/service/article/publication.go`，它把资格判断和内容写入串在一起。真正更新草稿的是 `backend/internal/repository/article/publish_draft.go`。更新条件包含作者、记录编号和当前状态。发布后沿用草稿的编号，所以原来的图和文件不用再传一遍。

写入成功也要区分去向。需要审核的帖子会先回到个人工作区，已经可以公开阅读的帖子才直接打开详情页。前端的 `postDestination` 处理这件事。

## 路线文件和配色笔记为什么要分开

[视频里的那条回复](showcase/04-replies.png)有一份配色笔记，楼主的帖子里则有一份散步路线。两份文件即使出现在同一个页面，归属也不同。作者编辑原帖、替换路线时，不应该碰到别人的回复。

| 要改的行为 | 对应位置 |
| --- | --- |
| 发帖、编辑时增减附件 | `backend/internal/repository/attachment/references.go` |
| 一条回复关联哪些附件 | `backend/internal/repository/attachment/reply_references.go` |
| 访客或已登录用户能不能读取文件 | `backend/internal/repository/attachment/visibility.go` |
| 文件本身的读写 | `backend/internal/storage/` |

上传到服务器的文件，先由上传者自己使用。文件和帖子或回复建立关联后，其他人能否读取，还要结合内容状态和版块的可见范围判断。排查「作者能下、访客不能下」时，先确认访客是否能看到那条内容。

这里有个容易忽略的区别。数据库事务能保证**正文和文件引用**一起提交，但文件本身存放在独立的目录里。迁移时只导出数据库，帖子可能还在，点开附件却找不到文件。

## 仪表盘上的数字

后台把「新增帖子」「新增评论」「新增用户」分开统计。「帖子与评论」是每天发帖数加评论数。比如一天新发了 3 篇帖、收到了 12 条回复，合计就是 15，和当天有多少人到访是两回事。

图表的数据选择在 `frontend/src/features/admin/components/insights/CommunityTrends.tsx`，刻度和曲线计算在 `frontend/src/features/admin/lib/trendGeometry.ts`。改完可以对照 `frontend/tests/trendGeometry.test.ts` 看空数据、单日数据和峰值的表现。按天对账时注意，日统计使用 UTC，页面更新时间按浏览器本地时间显示。

## 换服务器时，哪些东西要带走

目前交付的是 Linux x86_64 独立版。构建环境采用 Go 1.26、Node.js 24 或更高版本、pnpm 11.6.0。运行时有 Node.js 网关、Go 服务、PostgreSQL 和 Redis。Go 通过 GORM 访问 PostgreSQL，Redis 用于限流等运行状态。

迁移前，我会把 **PostgreSQL 数据、附件目录、本站配置** 当作同一批资料来备份，单独保管。源码包里给的是配置示例，不含正在运行的站点数据。恢复后先找一篇以前发过的帖子，下载原帖和回复里的旧文件，再发一篇新帖，分别检查读和写。

拿到源码后，可以按 `BUILD.txt` 组装运行目录，按 `DEPLOY.txt` 启动站点，再对照 `架构与验收.md` 复测。改发帖流程时还有两处现成的测试可看，分别是 `frontend/tests/publication.test.ts` 和 `backend/internal/repository/attachment/forum_test.go`。

[回到项目介绍](README.md) · [看演示画廊](GALLERY.md)
