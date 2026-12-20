# JEPA Research Notes（社区研究笔记）

> 由 WebVCP 1.2.0「仓库级想法森林」生成；本文件是 fork 分支上的研究笔记与索引，不代表上游官方立场。

## 研究问题

`研究一下最近比较火的JEPA模型` — 数据快照 2026-12-20（Asia/Shanghai）。

## 结论与主线

JEPA（Joint Embedding Predictive Architecture）是自监督表征学习 / 世界模型路线。自动匹配到 10 个仓库（官方 4、社区 4、CNB 镜像 2；我的仓库 0 命中），主线为：

**I-JEPA（图像，2023）→ V-JEPA（视频，2024）→ V-JEPA2（视频世界模型，2025）→ eb_jepa（社区示例/统一训练，2025 底）→ 2026 社区新工作**

CNB 上仅发现 V-JEPA2 模型镜像（`ai-models/facebook/vjepa2-vitg-fpc64-256`、`vjepa2-vitl-fpc64-256`），对应 GitHub 源仓库 `facebookresearch/vjepa2`。

## 自动匹配（双曲距离 + 关键词命中）

| 仓库 | 来源 | 角色 | 创建 | ★ | 综合分 | d_hyp |
|---|---|---|---|---:|---:|---:|
| [facebookresearch/jepa](https://github.com/facebookresearch/jepa) | github | 官方主线 | 2024-02-12 | 4315 | 0.7314 | 3.9742 |
| [facebookresearch/eb_jepa](https://github.com/facebookresearch/eb_jepa) | github | 官方主线 | 2025-12-21 | 837 | 0.6929 | 4.008 |
| [facebookresearch/vjepa2](https://github.com/facebookresearch/vjepa2) | github | 官方主线 | 2025-04-25 | 5034 | 0.6562 | 4.0392 |
| [facebookresearch/ijepa](https://github.com/facebookresearch/ijepa) | github | 官方主线 | 2023-06-12 | 3492 | 0.65 | 4.0514 |
| [JosefAlbers/vl-jepa](https://github.com/JosefAlbers/vl-jepa) | github | 社区 | 2025-12-31 | 97 | 0.7314 | 3.9743 |
| [HackTheWorlds/eb_jepa](https://github.com/HackTheWorlds/eb_jepa) | github | 社区 | 2026-06-14 | 2 | 0.6878 | 4.0124 |
| [Gen-Verse/RSI-Anything](https://github.com/Gen-Verse/RSI-Anything) | github | 社区 | 2026-10-08 | 1262 | 0.68 | 4.0191 |
| [iamvibhorsingh/MotionMatch](https://github.com/iamvibhorsingh/MotionMatch) | github | 社区 | 2025-11-04 | 3 | 0.6651 | 4.0317 |
| [ai-models/facebook/vjepa2-vitg-fpc64-256](https://cnb.cool/ai-models/facebook/vjepa2-vitg-fpc64-256) | cnb | CNB 镜像 | 2025-07-16 | 0 | 0.65 | 4.0811 |
| [ai-models/facebook/vjepa2-vitl-fpc64-256](https://cnb.cool/ai-models/facebook/vjepa2-vitl-fpc64-256) | cnb | CNB 镜像 | 2025-07-16 | 0 | 0.65 | 4.0813 |

算法：256 维 `embed()`（确定性特征哈希）→ 查询 `leaf`、仓库 `root` 的庞加莱球双曲距离；综合分 = 0.65×关键词分 + 0.35×余弦；主题词命中作为硬门槛。

## 时间线（关键事件）

- `2023-06-12` created · facebookresearch/ijepa — 创建仓库 facebookresearch/ijepa
- `2023-06-13` commit · facebookresearch/ijepa — Initial commit
- `2024-02-12` created · facebookresearch/jepa — 创建仓库 facebookresearch/jepa
- `2025-04-25` created · facebookresearch/vjepa2 — 创建仓库 facebookresearch/vjepa2
- `2025-07-16` created · ai-models/facebook/vjepa2-vitl-fpc64-256 — 创建仓库 ai-models/facebook/vjepa2-vitl-fpc64-256
- `2025-07-16` created · ai-models/facebook/vjepa2-vitg-fpc64-256 — 创建仓库 ai-models/facebook/vjepa2-vitg-fpc64-256
- `2025-11-04` created · iamvibhorsingh/MotionMatch — 创建仓库 iamvibhorsingh/MotionMatch
- `2025-12-21` created · facebookresearch/eb_jepa — 创建仓库 facebookresearch/eb_jepa
- `2025-12-31` created · JosefAlbers/vl-jepa — 创建仓库 JosefAlbers/vl-jepa
- `2026-02-03` commit · facebookresearch/eb_jepa — Merge pull request #6 from facebookresearch/unified_training
- `2026-03-17` commit · facebookresearch/vjepa2 — V-JEPA 2.1 (#130)
- `2026-06-14` created · HackTheWorlds/eb_jepa — 创建仓库 HackTheWorlds/eb_jepa
- `2026-10-08` created · Gen-Verse/RSI-Anything — 创建仓库 Gen-Verse/RSI-Anything

## 本次生态动作（真实执行）

- **新建研究仓库（CNB）**：<https://cnb.cool/dashan_hong/jepa-research>
- **研究待办 Issue（CNB #1）**：<https://cnb.cool/dashan_hong/jepa-research/-/issues/1>
- **社区跟进 PR（CNB #2）**：<https://cnb.cool/dashan_hong/jepa-research/-/pulls/2>
- **Star（GitHub，4 个官方仓库）**：`facebookresearch/vjepa2`、`facebookresearch/jepa`、`facebookresearch/ijepa`、`facebookresearch/eb_jepa`
- **Fork（GitHub）**：`facebookresearch/vjepa2` → <https://github.com/hbyx2014-agent/vjepa2>
- **本 PR**：在 fork 的 `research/jepa-notes` 分支添加本笔记，向 `hbyx2014-agent/vjepa2` 的 `main` 发起 PR（自验证 PR 能力；未向官方上游推送未经请求的 PR）。

## 方法与边界

- 匹配/时间线来自公开 API 与确定性本地投影；JEPA 主线标签为内置 curated seed，非 JEPA 查询走通用路径。
- GitHub 搜索按 stars 取每检索词前 8 候选，再按每源前 8 裁剪；人工补充候选（INTACT-JEPA、360-JEPA、open_solved_jepa、lightly、stable-worldmodel）见 CNB 仓库 `notes/jepa-timeline.md`，不参与自动排序/动作。
- CNB OpenAPI 无 commit/fork/star 写端点：CNB 内容由 git push 写入，star/fork/PR/commit 由 GitHub 承担；CNB 新建仓库与 issue 已在 App/CLI 动作层实测。
- 详细快照与算法参数见 CNB 仓库的 `data/repo-forest.json` 与 `README.md`。

