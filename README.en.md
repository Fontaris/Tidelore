[简体中文](README.md) | **English**

<h1 align="center">听澜 · Tidelore Pro</h1>

<p align="center">A community forum you can host on your own server. Open the same URL on your computer or phone.</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Fontaris/Tidelore/main/showcase/tidelore-pro.mp4"><b>Download demo · 00:58</b></a>　·　<a href="GALLERY.en.md">View eight original screenshots</a>　·　<a href="#how-a-post-is-published">Architecture</a>　·　<a href="#delivery-and-pricing">Delivery and pricing</a>　·　<a href="#contact">Contact</a>
</p>

<p align="center">
  <a href="showcase/01-overview.png"><img src="previews/01-overview.webp" width="32%" alt="Tidelore forum home, mobile reading view, and admin trends"></a>
  <a href="showcase/03-editor.png"><img src="previews/03-editor.webp" width="32%" alt="Add a sunset photo and walking route to a post and preview it before publishing"></a>
  <a href="showcase/04-replies.png"><img src="previews/04-replies.webp" width="32%" alt="Reply with a watercolor painting and color palette notes"></a>
</p>

One post in the demo is titled *Six Minutes Before Sunset, a White Sail Appeared on the Lake*.

The author shares a photograph and uploads the route for a lakeside walk. Scroll down and someone has painted a watercolor based on the photo, posted it in a reply, and attached notes about the colors.

I like this exchange in a forum. Months later, a newcomer can still find that reply, take photos along the same route, and come back to try those colors.

That is why I added file uploads to the comments section. **Both post authors and people who reply can share images and attachments.**

[Download the video to see the entire process](https://raw.githubusercontent.com/Fontaris/Tidelore/main/showcase/tidelore-pro.mp4) (MP4, approximately 30 MB). Writing the post begins at 00:09, the image reply appears at 00:23, and the admin dashboard appears at 00:41. Accounts, posts, and statistics in the demo are examples.

## Explore the community

<p align="center">
  <a href="showcase/02-topics.png"><img src="previews/02-topics.webp" width="32%" alt="Discover boards and follow topics"></a>
  <a href="showcase/05-questions.png"><img src="previews/05-questions.webp" width="32%" alt="View accepted answers in community Q&A"></a>
  <a href="showcase/06-profile.png"><img src="previews/06-profile.webp" width="32%" alt="An author's public profile and personal workspace"></a>
</p>

If you enjoy photographing sunsets, follow the Sunset Collection topic. To learn how to retain detail in both the sky and water, ask in the Q&A section, try the advice, and mark the most helpful answer as accepted. If you like the author, tap their avatar to read their other posts.

When reading long posts on a phone, the top bar retains only the back button and title, and the bottom navigation is hidden. If you need to leave halfway through writing, photos and attachments can be saved with your draft. Return to your personal area to continue. Other people see your public profile when they tap your avatar. Even as an administrator, you can browse your own posts like a regular user and enter the dashboard when you need to manage the site.

## Run your own community

<p align="center">
  <a href="showcase/07-admin.png"><img src="previews/07-admin.webp" width="43%" alt="Community trends, content breakdown, and site branding preview in the dashboard"></a>
  <a href="showcase/08-delivery.png"><img src="previews/08-delivery.webp" width="43%" alt="Pro source code, documentation, deployment, and technical Q&A"></a>
</p>

At the end of the video, I rename the site White Sail Photography Club. As I enter the name and tagline, the preview on the right updates immediately. The site icon, browser tab, and theme color can also be adjusted in the dashboard without rebuilding the frontend.

Only three new posts this week—does that mean the community has gone quiet? An older thread might have received dozens of replies. In the dashboard, separate post and comment counts, switch between the last 7, 30, or 90 days, and compare popular posts to see what people have been discussing.

## How a post is published

The forum and admin dashboard share one domain. Both use React 19 and TypeScript, with separate builds. **The forum uses server-side rendering with React Router, while the admin dashboard is a single-page application under `/admin/`.** Node.js serves pages and forwards API requests; the Go service handles publication rules, board permissions, and attachment ownership.

```mermaid
flowchart TD
    A["Browser"] --> B["Node.js gateway"]
    B -->|"Forum pages"| C["Forum SSR"]
    B -->|"/admin/"| D["Admin SPA"]
    B -->|"API and file requests"| E["Go · Gin"]
    E --> F[("PostgreSQL")]
    E --> G[("Redis")]
    E --> H["Attachment directory"]
```

For example, save the sunset post as a draft tonight and publish it tomorrow: it retains the same ID. During publication, the server writes the body, topics, and attachment references in one database transaction. If any write fails, the original draft remains. The color palette notes belong to the reply and are managed separately from the author's walking route file.

I documented a few easy-to-miss details in the [architecture notes](ARCHITECTURE.en.md), including how the editor handles repeated clicks, why a successful upload is separate from successful publication, and which data must move together when migrating the site.

## Delivery and pricing

Only **Tidelore Pro** is offered. Launch price: **CNY 3299**; regular price after the launch offer: **CNY 3999**.

- Complete source code for the forum frontend, admin dashboard, Node.js gateway, and Go backend, with build, deployment, and acceptance documentation.
- Deployment to your Linux x86_64 server, site configuration and joint acceptance testing, plus **7 days of technical Q&A**.
- Tidelore's own source code has no usage-scope limits: commercial use, further development, and deployment of multiple independent sites are permitted. The standalone edition does not need to connect to a licensing center to operate. Third-party components retain their respective licenses.

At delivery, you can publish a post with an attachment on your phone, switch to a regular account to reply with an image, and then download both files on a computer. This flow exercises writes, reads, permissions, and file storage in practice.

This public repository contains only demonstration materials and architecture documentation; full source code is delivered with the order. You provide the server and domain. Please agree in advance on the number of sites to deploy, any existing data migration, and custom features.

## Contact

I'm **Fontaris**. Tell me what kind of community you want to run and whether you already have a server.

[Email me](mailto:fontarisx@gmail.com?subject=Tidelore%20Pro)　·　QQ / WeChat `61553868`　·　[My other project, LinkIM](https://github.com/Fontaris/LinkIM)

[Download the offline demo](https://github.com/Fontaris/Tidelore/archive/refs/heads/main.zip) · Extract it and open `showcase/index.html` in your browser to view the video and original images.
