<div align="center">
  <img src="docs/media/huixu-icon.svg" width="92" alt="绘序图标" />
  <h1>绘序 Huixu Studio</h1>
  <p><strong>把灵感、素材、生成与交付，放进一张可以持续生长的画布。</strong></p>
  <p>面向个人创作者与视觉团队的 AI 图像 / 视频创作工作台。</p>
  <p>
    <a href="https://studio.seqvec.com/"><strong>在线体验</strong></a>
    · <a href="#核心能力">核心能力</a>
    · <a href="ROADMAP.md">产品路线</a>
    · <a href="SUPPORT.md">联系与反馈</a>
    · <a href="README_EN.md">English</a>
  </p>
  <p>
    <img alt="Product status" src="https://img.shields.io/badge/status-active-3f83c6" />
    <img alt="Version" src="https://img.shields.io/badge/version-0.2.5-203149" />
    <img alt="License" src="https://img.shields.io/badge/license-proprietary-ee9c78" />
  </p>
</div>

> [!IMPORTANT]
> 这是绘序的官方产品展示与反馈仓库，不包含产品源代码，也不是开源软件仓库。在线服务、品牌素材和产品界面均受相应条款保护。

![绘序无限画布工作流](docs/media/canvas-workflow.webp)

<p align="center"><sub>在同一张画布中组织素材、提示词、生成节点、结果版本与节点关系</sub></p>

## 绘序是什么

很多 AI 创作工具解决的是“一次生成”，但真实项目需要保存素材、比较版本、组织上下文、衔接图像与视频、交接工程，并知道每一笔资源消耗去了哪里。

绘序将这些环节收进同一个工作空间：你可以在无限画布上整理参考素材和提示词，通过节点关系串联生成过程，把有价值的结果继续作为下一步输入，并将完整工程分享给协作者或公开展示。

## 核心能力

| 能力 | 你可以做什么 |
| --- | --- |
| 无限画布 | 平移、缩放、多选、复制、撤销、对齐、连线和节点关系追踪 |
| 图像与视频生成 | 在同一画布中配置模型、画幅、分辨率、时长和批量结果 |
| 多模态参考 | 使用图片、视频与音频素材作为生成参考，保留素材上下文 |
| 画布分组 | 把复杂工作流收进可移动、可折叠的画布组，控制大型工程的信息密度 |
| 素材空间 | 上传、预览、复用和管理图片、视频、音频及文档素材 |
| 任务与版本 | 查看生成进度、结果版本、积分预占、失败退款和历史任务 |
| 工程分享 | 发布只读工程、设置封面与展示视频，并允许访客复制工程继续创作 |
| 团队协作 | 独立团队空间、成员角色、容量额度、积分预算与使用记录 |
| 模型路由 | 以公开能力组织多条模型线路，支持健康检测、降级和统一计费 |

## 真实产品界面

> 以下截图来自 `0.2.5` 演示环境，展示数据仅用于说明产品能力，实际界面与可用功能以在线版本为准。

### 生成配置留在创作上下文中

![画布内的视频生成配置](docs/media/generation-panel.webp)

提示词、参考素材、模型参数、预估积分和生成动作集中在画布内，不需要反复离开当前工程。

### 资源消耗清楚可查

![个人空间用量与积分流水](docs/media/workspace-usage.webp)

用户可以查看积分预占与返还、存储容量、最近流水和当前空间状态，不必依赖管理员查询。

### 工程在工作空间中持续沉淀

![工作空间与项目列表](docs/media/project-gallery.webp)

个人与团队空间独立核算，最近工程、全部画布和容量状态集中在同一工作台中。

### 运营与治理也是产品的一部分

![绘序运营管理后台](docs/media/operations-dashboard.webp)

运营后台覆盖用户、空间、画布、模型路由、素材存储、积分计费、审计与安全等日常管理环节。

## 从参考到成片

```mermaid
flowchart LR
  A[素材与灵感] --> B[无限画布组织]
  B --> C[图像生成与迭代]
  C --> D[视频生成与版本比较]
  D --> E[工程分享与团队交付]
  C --> B
  D --> B
```

生成结果不是工作流的终点。它可以继续回到画布，成为新的参考、分镜或版本分支。

## 生成产物

同一个工作空间可以沉淀角色参考、情绪分镜、场景画面和最终视频，让结果继续成为下一轮创作的上下文。

<table>
  <tr>
    <td width="50%"><img src="docs/media/generated-storyboard.webp" alt="情绪与镜头分镜" /></td>
    <td width="50%"><img src="docs/media/generated-character-sheet.webp" alt="角色多角度参考" /></td>
  </tr>
  <tr>
    <td align="center">情绪与镜头分镜</td>
    <td align="center">角色多角度一致性参考</td>
  </tr>
</table>

![AI 生成场景画面](docs/media/generated-museum-scene.webp)

### 视频生成结果

![15 秒 AI 生成视频动态预览](docs/media/generated-video-preview.webp)

<p align="center"><strong>15 秒无声动态预览</strong> · <a href="https://github.com/YOYOLnFu/huixu-studio-canvas/raw/refs/heads/main/docs/media/ai-generated-video.mp4">下载 MP4 原片</a> · H.264 · 1280×720</p>

## 适合谁

- 需要反复比较图像和视频版本的个人创作者
- 管理商品视觉、广告创意与社媒素材的内容团队
- 希望统一模型入口、用量和项目资料的工作室
- 需要把 AI 生成过程沉淀为可复用工程的视觉从业者

## 当前状态

绘序正在持续迭代，当前公开版本为 `0.2.5`。画布、素材、生成任务、工程分享、团队空间、积分账单和模型路由已经形成完整基础闭环。详细进展见 [更新记录](CHANGELOG.md) 和 [产品路线](ROADMAP.md)。

在线体验：[studio.seqvec.com](https://studio.seqvec.com/)

> 新注册账号默认不赠送生成积分。你仍可浏览公开内容、创建画布和整理素材；调用付费模型前需要充值或由团队空间分配预算。

## 反馈与合作

- 产品问题：提交 [Bug Report](../../issues/new?template=bug_report.yml)
- 功能建议：提交 [Feature Request](../../issues/new?template=feature_request.yml)
- 安全问题：请先阅读 [SECURITY.md](SECURITY.md)，不要在公开 Issue 中披露漏洞细节
- 商务、私有化和合作：发送邮件至 [yoyo@seqvec.com](mailto:yoyo@seqvec.com)，或添加微信

<p align="center">
  <img src="docs/media/wechat-contact.png" width="280" alt="绘序商务联系微信二维码" />
  <br />扫码添加微信，备注“绘序”或你的合作事项
</p>

## 关于这个仓库

本仓库只用于：

- 展示绘序的产品方向与公开能力
- 发布版本摘要和路线图
- 收集产品反馈与功能建议
- 提供公开演示素材和品牌使用边界

本仓库不提供：源代码、部署包、数据库结构、模型密钥、内部接口、生产配置或客户数据。详见 [许可声明](LICENSE) 与 [品牌规范](BRAND.md)。

---

<div align="center">
  <strong>绘序，让创作过程本身也成为可以复用的作品。</strong>
  <br />
  <sub>Copyright © 2026 Huixu Studio. All rights reserved.</sub>
</div>
