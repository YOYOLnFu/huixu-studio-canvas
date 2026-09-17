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
    <img alt="Version" src="https://img.shields.io/badge/version-1.0.4-203149" />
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
| 图形化生成配置 | 用真实比例图形选择画幅，用清晰度矩阵选择输出规格，配置过程保持在当前画布 |
| 多模态参考 | 使用图片、视频与音频素材作为生成参考，保留素材上下文 |
| 多结果预览 | 同一生成卡片中的多张图片或视频支持上一张、下一张切换和独立预览 |
| 图片与视频工具 | 支持裁剪、旋转、镜像、局部擦除、自由切分、截帧、分离音频和区间处理 |
| 画布分组 | 把复杂工作流收进可移动、可折叠的画布组，控制大型工程的信息密度 |
| 素材空间 | 上传、预览、复用和管理图片、视频、音频及文档素材 |
| 任务与版本 | 查看生成进度、结果版本、积分预占、失败退款和历史任务 |
| 工程分享 | 发布只读工程、设置封面与展示视频，并允许访客复制工程继续创作 |
| 团队协作 | 独立团队空间、成员角色、容量额度、积分预算与使用记录，成员继承空间所有者的统一模型权限组 |
| 智能体与分镜 | 在画布内用技能驱动 AI 助手整理思路、生成节点，并把脚本拆成可执行的分镜 |
| 提示词与模板 | 沉淀可复用提示词、官方模板与画布模板，让下一个工程不必从空白开始 |
| 服务与支持 | 在产品内提交客服工单并接收处理回复，公告、协议与版本说明集中在同一处 |
| 模型治理 | 模型分类、图形、用户权限组、线路健康和统一计费由后台集中管理 |
| 模型路由 | 以公开能力组织多条模型线路，支持健康检测、降级和统一计费 |

## 真实产品界面

> 以下截图来自当前公开展示版本 `1.0.4`，用于说明产品界面与交互方向；截图中的数据是展示素材，不代表任何演示或正式环境配置。

### 图形化生成配置留在创作上下文中

![画布内的图像生成配置](docs/media/generation-panel.webp)

提示词、参考素材、模型参数、画幅图形、清晰度和生成动作集中在画布内，不需要反复离开当前工程。模型、参数、价格和发送操作保持紧凑对齐，编辑区可以保留更多上下文。

### 图像与视频结果都能继续浏览

<table>
  <tr>
    <td width="50%"><img src="docs/media/video-generation.webp" alt="画布内的视频生成配置与参考素材" /></td>
    <td width="50%"><img src="docs/media/canvas-workflow.webp" alt="画布内的多节点生成工作流" /></td>
  </tr>
  <tr>
    <td align="center">视频参数、参考素材与结果预览</td>
    <td align="center">多张结果在同一画布中继续流转</td>
  </tr>
</table>

同一生成卡片中的多张图或多段视频可以直接切换预览；参考素材以可识别的缩略图堆叠呈现，点击即可查看具体素材。

### 资源消耗清楚可查

![个人空间用量与积分流水](docs/media/workspace-usage.webp)

用户可以查看积分预占与返还、存储容量、最近流水和当前空间状态，不必依赖管理员查询。

### 工程在工作空间中持续沉淀

![工作空间与项目列表](docs/media/project-gallery.webp)

个人与团队空间独立核算，最近工程、全部画布和容量状态集中在同一工作台中。

### 运营与治理也是产品的一部分

![绘序运营管理后台](docs/media/operations-dashboard.webp)

运营后台覆盖用户、空间、画布、模型路由、模型权限组、智能体技能、素材存储、充值与套餐、客服工单、积分计费、审计与安全等日常管理环节。

### 系统状态与运行边界清晰可见

![绘序系统状态与运行监控](docs/media/system-status.webp)

系统状态页集中展示运行环境、数据库与生成队列、存储服务和当前版本信息，便于运营人员快速判断平台健康度。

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

绘序正在持续迭代，当前公开展示版本为 `1.0.4`。画布、素材、生成任务、工程分享、团队空间、积分账单、媒体处理和模型路由已经形成完整基础闭环；近期重点补齐了图形化生成配置、多结果预览、模型治理和系统状态展示。详细进展见 [更新记录](CHANGELOG.md) 和 [产品路线](ROADMAP.md)。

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
