[简体中文](ARCHITECTURE.md) | **English**

[Tidelore home](README.en.md) / Architecture notes

# Starting with a draft that has attachments

If you plan to extend Tidelore, I suggest starting with a small exercise. Add an image and two documents to a post, then save it as a draft. Close and reopen the page, remove one document, and publish the post. Finally, open it using another account to see what can be downloaded.

This example crosses the editor, gateway, Go service, and storage, connecting the boundaries between several projects. The following applies to **Tidelore Pro 1.0.8 Standalone Edition**. File paths are relative to `Tidelore-Pro/` in the delivery package.

## One domain, two frontends

The browser first reaches `frontend/server.mjs`, the HTTP entry point for the entire site. The forum and admin dashboard have separate React Router build configurations and distinct output directories.

| Requested address | Handler | Relevant code |
| --- | --- | --- |
| Home, post detail, author profile | The forum uses React 19 and TypeScript; React Router renders pages on the server | `frontend/react-router.config.ts`, `frontend/src/forum-app/` |
| `/admin/` and its subpages | The gateway serves admin static assets and the SPA entry point; navigation happens in the browser | `frontend/admin/react-router.config.ts`, `frontend/admin/app/` |
| `/api/`, `/uploads/`, `/store/` | The gateway forwards requests to the Go service; Gin handles API routes | `frontend/server.mjs`, `backend/internal/handler/` |

This is useful when modifying the interface. To add a reading table of contents to the post detail page, start at `frontend/src/pages/posts/detail/`. To change the dashboard trend charts, go directly to `frontend/src/features/admin/components/insights/`. Both entry points can share frontend components while keeping build outputs separate.

## Saving a draft versus publishing

The editor's form state is managed by `frontend/src/pages/posts/new/useNewPostForm.ts`. Selecting Save draft temporarily marks the submission as a draft, then restores the original publication mode when it finishes. If saving fails, the next Publish action still follows the original selection.

`frontend/src/features/post/publication.ts` assembles the body, cover, and attachment IDs. While a write request from the same editor is pending, repeated clicks issue only one submission. Retrying is allowed once the request finishes. This protection applies only to the current editor; when two browsers edit the same draft, the server still decides whether an update is allowed.

```mermaid
sequenceDiagram
    participant U as Editor
    participant S as Go publication service
    participant P as PostgreSQL
    U->>S: Submit draft ID, body, topics, and attachment IDs
    S->>P: Begin transaction, verify permission, and lock draft
    alt Draft still publishable by the current author
        S->>P: Update original record and topics, verify and sync attachment references
        alt All writes succeed
            S->>P: Commit transaction
            S-->>U: Return post ID and moderation status
        else A write fails
            S->>P: Roll back changes
            S-->>U: Return error and retain original draft
        end
    else Draft state or ownership changed
        S->>P: End transaction without publishing
        S-->>U: Return error
    end
```

I would first look at `backend/internal/service/article/publication.go`, which connects permission checks with content writes. The draft is actually updated by `backend/internal/repository/article/publish_draft.go`. The update conditions include author, record ID, and current state. Publication retains the draft ID, so existing images and files do not need to be uploaded again.

A successful write still has different destinations. Posts requiring moderation return to the personal workspace; only posts that can already be read publicly open their detail page directly. The frontend's `postDestination` handles this.

## Why walking routes and color notes are kept separate

[The reply in the video](showcase/04-replies.png) contains color palette notes, while the original post contains a walking route. The files have different owners even if displayed on the same page. Editing the original post and replacing its route should not affect someone else's reply.

| Behavior to change | Relevant location |
| --- | --- |
| Add or remove attachments while publishing or editing | `backend/internal/repository/attachment/references.go` |
| Attachments associated with a reply | `backend/internal/repository/attachment/reply_references.go` |
| Whether visitors or signed-in users can read a file | `backend/internal/repository/attachment/visibility.go` |
| File reads and writes | `backend/internal/storage/` |

A file uploaded to the server is initially available to its uploader. Once associated with a post or reply, access by others depends on content state and board visibility. When diagnosing a case where the author can download a file but a visitor cannot, first check whether the visitor can see that content.

There is an easy-to-miss distinction here. A database transaction can commit **the body and file references** together, but the files themselves are stored in a separate directory. Exporting only the database during migration may preserve posts while leaving their attachments missing.

## Dashboard figures

The dashboard tracks new posts, new comments, and new users separately. Posts and comments combines daily post and comment counts. For example, 3 new posts and 12 replies in one day total 15. That is different from the number of visitors that day.

Chart data selection is in `frontend/src/features/admin/components/insights/CommunityTrends.tsx`; scale and curve calculations are in `frontend/src/features/admin/lib/trendGeometry.ts`. After an edit, use `frontend/tests/trendGeometry.test.ts` to check empty data, single-day data, and peaks. When reconciling daily figures, note that daily statistics use UTC, while the page update time is shown in the browser's local time.

## What must move when changing servers

The current delivery is the Linux x86_64 Standalone Edition. The build environment uses Go 1.26, Node.js 24 or later, and pnpm 11.6.0. Runtime components include the Node.js gateway, Go service, PostgreSQL, and Redis. Go accesses PostgreSQL through GORM, while Redis manages runtime state such as rate limiting.

Before migration, I would back up **PostgreSQL data, the attachment directory, and this site's configuration** together and keep them separately. The source package contains configuration examples, not live site data. After restoration, first find an earlier post and download old files from both the original post and replies, then publish a new post to check reads and writes separately.

Once you have the source code, follow `BUILD.txt` to assemble the runtime directory, `DEPLOY.txt` to start the site, and `架构与验收.md` (Architecture and Acceptance) to retest. If you change the publishing flow, two existing tests are useful: `frontend/tests/publication.test.ts` and `backend/internal/repository/attachment/forum_test.go`.

[Back to the project overview](README.en.md) · [View the demo gallery](GALLERY.en.md)
