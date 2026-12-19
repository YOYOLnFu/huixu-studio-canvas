<div align="center">
  <img src="docs/media/yinglu-icon.png" width="92" alt="Yinglu icon" />
  <h1>Yinglu</h1>
  <p><strong>From a single idea to a finished production.</strong></p>
  <p>An all-in-one AI workspace for images, video, short drama, motion comics, e-commerce visuals and team production.</p>
  <p>
    <a href="https://yinglu.seqvec.com/"><strong>Try Yinglu</strong></a>
    · <a href="README.md">中文</a>
    · <a href="ROADMAP.md">Roadmap</a>
    · <a href="SUPPORT.md">Support</a>
  </p>
  <p>
    <img alt="Product status" src="https://img.shields.io/badge/status-active-b7f34a" />
    <img alt="Version" src="https://img.shields.io/badge/version-1.0.4-111111" />
    <img alt="Updated" src="https://img.shields.io/badge/updated-2026.12-2ea7ff" />
  </p>
</div>

> [!IMPORTANT]
> This is the official product showcase and feedback repository for Yinglu. It does not contain the Yinglu source code and is not an open-source software repository. Online services, brand assets and product interfaces are protected by their applicable terms.

![Yinglu creation entry and inspiration feed](docs/media/yinglu-home.webp)

<p align="center"><sub>Start image, video, text and agent work from one entry point, then carry ideas, references and results into an infinite canvas</sub></p>

## What Is Yinglu

An AI generator answers one prompt at a time. Real projects also need character consistency, reusable props and scenes, storyboards, shot images, video segments, version comparison, team budgets and a clear handoff.

Yinglu brings those steps into one workspace. Start from a prompt or reference, organize nodes and relationships on an infinite canvas, build reusable asset cards for characters, props and scenes, or use an agent to turn a goal into executable production stages. Dedicated short-drama, motion-comic and e-commerce workspaces carry projects through final episode assembly, batch assets and product-image delivery.

Results do not have to be endpoints. Images, video, voice and prompts can return to the canvas as context for the next iteration.

## Recent Highlights

- **Asset card center**: characters, props and scenes share one reusable structure. Characters support looks, reference views, expression sheets and voice profiles; props support versions, multi-angle views and detail sheets; scenes support states, plans, panoramas and reverse shots. Main images can be selected and regenerated explicitly, and canvas references use the current main image by default.
- **Cross-workflow asset references**: character and prop cards act as subject references while scene cards act as background references in canvas generation. Short-drama cast, prop and scene settings can bind matching asset cards and read the locked card reference during shot and video generation.
- **Bulk replacement for repeated mentions**: `@` references show occurrence counts and can replace or remove every same-name mention while preserving the original reference metadata.
- **E-commerce visual workspace**: quick scenarios, image types, platforms, languages and visual styles; per-image model, aspect ratio, clarity and output count; version history and ZIP export of the selected versions.
- **Short-drama workflow**: import UTF-8 `.txt` / `.md` novels, follow a dynamic next-step guide, open an episode in a dedicated refinement canvas, and assemble finished video segments into a full episode MP4 on the server.
- **Canvas agent and one-click production**: a production wizard turns a goal into setting cards, storyboards, shot images, video segments and a final output. Confirmed budgets lead to dependency-aware execution with per-node progress, stop and resume.
- **Expanded video generation**: multimodal references, first/last-frame mode, video editing and video extension, plus previous/next preview for multi-image and multi-video results.
- **Workspace experience**: unified navigation, creation home, inspiration feed, saved personal generation preferences, inline card renaming, smart reference completion, creator profiles and honors.
- **Billing and benefits**: WeChat and Alipay top-ups, point ledgers, team budgets, shared quota pools and monthly plans with reservations, settlement, refunds and usage history.
- **Compliance and security governance**: content-safety rule libraries and hit records, login protection and audit, full generation-call timelines, compliance feature switches, review/support/operations notifications, compliance case handling and algorithm records, emergency response and admin operation audit; generated content includes explicit notices, file labels and provenance information.

## Core Capabilities

| Capability | What you can do |
| --- | --- |
| Unified creation entry | Switch between image, video, text and agent modes, starting from the inspiration feed or a blank canvas |
| Infinite canvas | Pan, zoom, multi-select, copy, undo, group, connect nodes, inspect relationships and publish read-only previews |
| Image and video generation | Configure model, aspect ratio, clarity, duration, output count and estimated points; use multimodal references, first/last frames, video editing and extension |
| Multi-result previews | Switch among images or video segments inside one generation card and reuse any result as the next input |
| Asset card center | Keep character, prop and scene looks, versions, states, main images, reference views, prompts and voice profiles together |
| Structured references | Mention canvas nodes, assets, asset cards and character voices with `@`, with occurrence counts and bulk replacement |
| Canvas agent | Turn a goal into staged plans and executable nodes, confirm the budget, run dependent work in parallel or sequence, then stop or resume |
| Short drama and motion comics | Novel import, storyboards, shot images, refinement canvas, video segments, full-episode MP4 assembly and production proof PDF |
| E-commerce visuals | Product and style references, per-image model and specifications, copy and visual direction, version comparison and ZIP export |
| Storyboards and 3D previs | Organize storyboard, directing and previs work in the same workspace before image and video generation |
| Media tools | Crop, rotate, mirror, erase, split, capture frames, extract audio, process ranges and explore 360° panoramas |
| Assets and history | Manage image, video, audio and document assets; inspect task progress, project history, result versions and retries |
| Inspiration and creator profiles | Browse public prompt inspiration and bring it into creation; publish a profile, works, honors and public contact details |
| Sharing and teams | Publish read-only projects with covers and showcase video; teams support roles, storage, point budgets and usage records |
| Tasks, billing and benefits | Review reservations, settlement, refunds, storage usage, top-up orders, team budgets, shared quota pools and monthly plans |
| Model governance and routing | Model categories, icons, access groups, route capabilities, health checks, concurrency, fallback, unified billing and admin visibility |
| Compliance and provenance | Explicit AI-content labels, content-safety rules and hit records, login and admin audit, generation call trails, review notifications, algorithm records, emergency response and data retention |

## Product Interface

> The screenshots below illustrate the current product interface and interaction direction and were collected through `2026-12`. Account names, point balances, workspaces, works and generated results shown in the screenshots are interface examples only and do not represent a demo or production configuration.

### Unified Workbench

![Yinglu creation workbench](docs/media/yinglu-workbench.webp)

The workbench brings the creation entry, recent canvases, creative skills, quick actions, personal points and team budget onto one page so work can start from an idea, an existing project or a repeatable workflow.

### Unified Creation Entry

![Yinglu creation home](docs/media/yinglu-home.webp)

Image, video, text and agent creation share one entry point. Goals, references and settings can continue into the canvas workflow.

### Inspiration Feed

![Yinglu inspiration feed](docs/media/yinglu-inspiration.webp)

Browse public prompts and examples by source, content type and category; inspect the method, copy the prompt or bring it into your own workflow.

### Canvas Library and Project Management

![Yinglu canvas library](docs/media/yinglu-canvas-library.webp)

Canvases in a workspace are presented with covers, names and update times, with search, continue-editing and new-canvas actions. Results from short drama, e-commerce, storyboards and character design remain available as project assets.

### Image Generation Workbench

![Yinglu image generation workbench](docs/media/yinglu-image-studio.webp)

Configure the output scenario, prompt, skills, references, model and specifications on the left, inspect the current work in the center, and review running tasks and generation history on the right.

### Video Generation Workbench

![Yinglu video generation workbench](docs/media/yinglu-video-studio.webp)

The video workbench organizes prompts, first frames or reference videos, motion references, model choice and budget around a shot goal, with results and previous clips on the same page.

### E-commerce Creation Workbench

![Yinglu e-commerce creation workbench](docs/media/yinglu-ecommerce-workbench.webp)

E-commerce creation progresses through preparing materials, choosing a visual direction, confirming the plan, generating images and exporting deliverables, with product details, image types and composition requirements in one side panel.

### Asset Card Center

<table>
  <tr>
    <td width="50%"><img src="docs/media/yinglu-asset-character.webp" alt="Yinglu character asset card" /></td>
    <td width="50%"><img src="docs/media/yinglu-asset-scene.webp" alt="Yinglu scene asset card" /></td>
  </tr>
  <tr>
    <td align="center">Character card: identity, looks, reference views, voice and reference format</td>
    <td align="center">Scene card: subject anchor, states and plans, reference views and reference format</td>
  </tr>
</table>

Asset cards turn characters, props and scenes from one-off assets into reusable creative entities across canvases, short drama and e-commerce workflows. Completeness checks, summaries, main images, reference copying and prompt snapshots help teams stay consistent.

### Canvas Workflow

![Yinglu asset cards and video generation nodes on a canvas](docs/media/yinglu-canvas-workflow.webp)

Character cards, scene cards, image results and video generation nodes connect on one infinite canvas. Node relationships, asset versions and generation state remain traceable, and each result becomes input for the next step.

## Compliance and Security Governance

Yinglu brings content safety, account security, generation traceability, risk handling, notification routing and admin audit into one governance system. The admin screenshots below have been redacted to remove account details, contact information, source addresses, prompts, internal route identifiers, sensitive terms and specific user IDs.

### Content-Safety Rule Library

![Yinglu admin content-safety rule library](docs/media/yinglu-admin-content-safety.webp)

The content-safety page manages the rule library, hit records, benign phrases, rule testing, statistics and version snapshots. Each rule carries a category, severity, enabled state, legal basis and version, with batch import and rule creation. Audit options cover original-text retention periods, hit-text retention and email blocking so teams can validate rules continuously and retain compliance evidence.

### Login Protection and Login Audit

![Yinglu admin login and permission audit](docs/media/yinglu-admin-login-audit.webp)

Login and permissions includes login protection, role permissions and login audit. Audit records cover successful logins, registration and related events, with filters for time, event, result and keywords. Each record keeps the account, operator, source address, client, result, reason and timestamp for investigating abnormal logins and tracing account-security events.

### End-to-End Generation Call Logs

![Yinglu admin generation call logs](docs/media/yinglu-admin-call-logs.webp)

Call logs break a generation request into submission parameters, platform queue, execution route, upstream task and task result, retaining operation type, aspect ratio, clarity, reference counts, stage timestamps and settlement status. When a request is waiting for review, fails or delivers abnormally, operators can locate the exact stage from one view.

### Compliance Feature Switches

![Yinglu admin compliance feature switches](docs/media/yinglu-admin-feature-switches.webp)

Feature switches independently control explicit labeling, generated-result review, uploaded-asset review, compliance export and retention, exemption requests, email notifications and overview compliance metrics. Changes take effect immediately, and disabling a compliance-restricted switch is written to the admin operation audit.

### Review, Support and Operations Notifications

![Yinglu admin notification settings](docs/media/yinglu-admin-notifications.webp)

Notification settings configure recipients for review, support and operations groups, with independent event switches for suspected or confirmed generation violations, suspicious or violating uploads, user reports, appeals, support tickets, site-status incidents and account-security reminders. Delivery history retains all, failed, pending and delivered states and supports immediate delivery.

### Compliance Case Handling and Algorithm Records

![Yinglu admin compliance case handling](docs/media/yinglu-admin-compliance-cases.webp)

The compliance workspace covers pending cases, generation traces, exemption ledgers, data and retention, with filters for time, case type, status and keywords. It also maintains account-closure balance records, algorithm records and emergency event history, with entry points for adding algorithm records and recording platform-level pause, isolation and recovery actions.

### Admin Operation Audit

![Yinglu admin operation audit](docs/media/yinglu-admin-operation-audit.webp)

Operation audit searches governance actions by operator, operation, target, time range and source, recording the action name, description, operator, target type, source environment and timestamp. It covers key administrative changes such as public model status, candidate-route checks, user-profile updates and point adjustments.
## From Reference to Finished Output

```mermaid
flowchart LR
  A[Prompt and references] --> B[Unified creation entry]
  B --> C[Asset cards: character / prop / scene]
  C --> D[Storyboard and shot design]
  D --> E[Image generation and version comparison]
  E --> F[Video generation / editing / extension]
  F --> G[Refinement canvas]
  G --> H[Episode or e-commerce delivery]
  H --> C
  E --> B
```

Asset cards keep characters, props and scenes consistent; the canvas preserves generation relationships; dedicated workspaces carry the project to a deliverable result.

## Generated Results

A single workspace can hold character references, story beats, scene images and final video so each iteration becomes context for the next one.

<table>
  <tr>
    <td width="50%"><img src="docs/media/generated-storyboard.webp" alt="Emotion and shot storyboard" /></td>
    <td width="50%"><img src="docs/media/generated-character-sheet.webp" alt="Multi-angle character reference" /></td>
  </tr>
  <tr>
    <td align="center">Emotion and shot storyboard</td>
    <td align="center">Multi-angle character consistency</td>
  </tr>
</table>

![AI-generated scene](docs/media/generated-museum-scene.webp)

### Generated Video

![Animated preview of the 15-second AI-generated video](docs/media/generated-video-preview.webp)

<p align="center"><strong>15-second silent animated preview</strong> · <a href="https://github.com/YOYOLnFu/huixu-studio-canvas/raw/refs/heads/main/docs/media/ai-generated-video.mp4">Download the original MP4</a> · H.264 · 1280×720</p>

## Who It Is For

- Creators who compare multiple image and video iterations
- Visual teams producing short dramas, motion comics, storyboards and advertising films
- E-commerce teams generating product hero images, detail pages, ad creatives and social content in batches
- Studios that want unified model access, reusable assets, team budgets and reliable delivery

## Product Status

Yinglu is under active development. The current public showcase version is `1.0.4`, with showcase content updated through `2026-12`. The infinite canvas, unified creation entry, asset cards, image and video generation, short-drama and e-commerce workspaces, teams, billing and model governance form one connected workflow. See [CHANGELOG.md](CHANGELOG.md) and [ROADMAP.md](ROADMAP.md) for details.

Online product: [yinglu.seqvec.com](https://yinglu.seqvec.com/)

> Models, prices, promotions, payment options and availability are determined by the live product and server response.

## Feedback and Contact

Use the [Bug Report](https://github.com/YOYOLnFu/huixu-studio-canvas/issues/new?template=bug_report.yml) or [Feature Request](https://github.com/YOYOLnFu/huixu-studio-canvas/issues/new?template=feature_request.yml) issue templates. Please read [SECURITY.md](SECURITY.md) before reporting a security issue, and do not publish vulnerability details in a public issue.

For partnerships, private deployment or business inquiries, email [yoyo@seqvec.com](mailto:yoyo@seqvec.com) or scan the WeChat QR code below.

<p align="center">
  <img src="docs/media/wechat-contact.png" width="280" alt="Yinglu business contact WeChat QR code" />
  <br />Please mention “Yinglu” or your collaboration topic.
</p>

## About This Repository

This repository is used only to:

- Present Yinglu's product direction and public capabilities
- Publish release summaries and the product roadmap
- Collect product feedback and feature requests
- Host public showcase media and brand-use boundaries

It does not contain source code, deployment packages, database schemas, model keys, internal APIs, production configuration or customer data. See [LICENSE](LICENSE) and [BRAND.md](BRAND.md).

---

<div align="center">
  <strong>Yinglu — give every idea its own path.</strong>
  <br />
  <sub>Copyright © 2026 Yinglu Creative Platform. All rights reserved.</sub>
</div>