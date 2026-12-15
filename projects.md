# 项目清单（重写于 2026-10-10）

> 详细档案在 `projects/`，每个文件标归档日期与来源会话。
> 规则：任一时刻在飞论文 ≤2、demo ≤1；每个项目必须有一个"公开日期"。

## 研究主线
我研究人如何感知机器演奏的音乐，并造出能演奏和教学的音乐机器。
两个终极项目：A 四手联弹机器人（音乐从机器出）；B EEG 驱动音乐（音乐从脑出，做控制版不做重建版）。两者都是博士阶段的事。robot pet 是独立项目，目标是用动作设计做出宠物交互感；它的动作系统将来可能被四手联弹复用，但不以此为目标（2026-10-10 按我的意思拆开）。

## 分层清单

| 层 | 项目（侧栏名） | 状态 | 公开日期 | 交付物 | 档案 |
|---|---|---|---|---|---|
| 一 · 有截止 | eeg 论文建档发布（PeerJ，Paper 1） | 十月版（10-29 读）：已改为 10 人、cued vs uncued 配对分折的验证方法学论文；投前三件必做见档案；投 PeerJ CS | 2026-11 最低限度 / 2026-12 含对齐 | 投稿 + 公开 pipeline 仓库（MNE） | projects/eeg-openmiir-paper.md |
| 一 · 有截止 | eeg-robotic-human（Shimon 观众 EEG 研究） | 基础框架（2026-10-22）；我领 IRB 和写作 | IRB 2026-11；数据 2027 春 | 合一 protocol；HRI 2028 late-breaking | — |
| 一 · 有截止 | robot pet | 基础框架（2026-10-22）；真机已验证跟随 / 注视 / 归位；七步计划 | 2027-03 | 三分钟视频；作品路线 | projects/robot-pet.md |
| 二 · 条件触发 | 钢琴视觉化教育系统（v0.0.7，儿童钢琴项目） | 系统接近完成（2026-10-22 我说"快出来了"）；待 PI | 2026-10 约 Freeman / Weinberg | 有 PI → 进第一层；无 PI → demo + 作品集 | projects/piano-visual-education.md |
| 二 · 条件触发 | 音乐表演分析 Agent（perfagent） | 接近完成（2026-10-22 我说"快出来了"）；研究 1 论文未开始 | 2027-03 评估 | PeerJ 投出后补论文槽，先做研究 1（误差传播，无需被试） | projects/music-performance-agent.md |
| 已封档 | 小节号自动标注（measure-numbers） | MVP 封档 2026-10-12，线上可用 | GitHub 干净快照后公开 | perfagent 看谱层零件 + 作品集条目；不续做 roadmap | projects/measure-numbers.md |
| 三 · 排队 | 钢琴四手联弹机器人平台（终极 A） | 独立项目；待 pet 动作系统成型后评估复用 | 不定 | — | — |
| 三 · 排队 | 终极 B 阶段二（EEG 参数驱动机器演奏） | 构想；挂在四手联弹之后 | 不定 | 一个参数、3 人 pilot | — |
| 三 · 排队 | 音乐治疗线；pet 语音 | 构想 | 不定 | — | — |
| 支撑 | 机器学习入门教学；论文选题思路 | — | — | — | — |

## 能不能做出来、做出来去哪
见 `decisions/project-feasibility.md`（2026-10-19）：2027-03 前真正能完成的只有 PeerJ、measure-numbers（已完成）、pet 视频；每个项目的第一去处、第二去处、给谁看列在一页表里。

## 每周时间（到 PeerJ 投出）
PeerJ 6h → 投出后转给 pet；Shimon 8h；pet 6h → 12h；perfagent ≤4h；视觉系统只做约会和真琴记录。

## 对每个项目的看法（2026-10-10）
- PeerJ：最完整资产（不是最强）；研究意义有限但验证规范，价值在闭环。投出当天公开仓库。2026-10-19 读过六月版后的评估见 projects/eeg-openmiir-paper.md。
- Shimon：问题好、框架对、角色对；风险是慢。IRB 与被试流程复用到视觉系统。
- pet：七步切分最好；终点是宠物交互感，作品路线。动作设计八条见档案。
- perfagent：概念最完整、最诚实；守得住的是评测基准和编造率测量，不是"做了个 agent"。与"不做 MIR"张力可控。
- 视觉系统：七个里最"Media Lab"的一个，Machover 组兴趣（音乐学习、通过音乐学习、健康干预）与之重合；MIT demo 候选与四手联弹并列。PI 最可能是 Freeman。
- 终极 B：只做阶段二一个参数。
- 整体：主题统一；短板是只有 PeerJ 接近完成，其余全是 v0.x；价值在交付那一刻解锁。

## 改名规则
- 2026-10-22 起加第三张标签：HCI / 人机交互研究（lab 原生标签）。pet、视觉系统、捏握乐器、Shimon 观众研究都能这样讲。
pet → 社交机器人、表现性动作、HRI；四手联弹 → 具身智能、机器人音乐；EEG 项目 → 神经解码、脑机接口；合起来 → 脑信号驱动的具身交互；perfagent → 计算音乐学 / Agent 评估（讲问题不讲工具）；视觉系统 → music-based intervention。

## 对两条路线的价值
- 对 PhD：PeerJ + Shimon 是神经线材料；pet + 视觉系统是具身线与 MIT 材料（Hoffman 的 Blossom / Kip、Weinberg 的 Shimi、Bresin 的机器人动作都对 pet 的口味）；perfagent 对港科广 CMA、计算音乐学方向有用。
- 对回国工作：EEG pipeline 对应 BCI 研究院；pet / 四手联弹对应具身智能；perfagent、视觉系统对应创业备选。

## 2026-10-22 状态更新
我说：视觉系统和 perfagent 都快出来了；小节标注已做好；剩 lab 的 EEG 和 pet 还在基础框架。
含义：三个"软件"项目先于两个"实验 / 硬件"项目成熟，和可行性表的预测一致。快出来的两个要立刻定公开日期：视觉系统 → 两分钟录屏 + 约 Freeman / Weinberg；perfagent → 系统封版，转研究 1 论文。慢的两个（Shimon、pet）才是 2027 春真正要花时间的。

- 2026-11-09：TISMIR 论文（大模型曲式分析对照）已投，详见 `projects/tismir-sonata-llm.md`。状态：进行中。
- 2026-11-27：Wenku（macOS 文献管理软件，自用，v0.13.1）建档，见 `projects/wenku.md`。主线之外。
- 2026-11-27：Colab 上跑 MiniMax H3 视频模型做约 3 分钟连贯人物视频（参考图锁长相、LoRA、分段接续、ffmpeg 拼接）。纯个人玩，不商用，不进研究材料，不单独建档。
- 2026-11-27：钢琴视觉化教育系统状态更新（搭画版为主线，无真人数据），见 `projects/piano-visual-education.md`。
- 2026-11-28：混合接口系统（VR + 脑电 + 肌电 + 机械臂）建档，见 `projects/hybrid-interface.md`。个人项目唯一槽位，并入原 robot pet。状态：进行中（设备在路上）。
- 2026-12-01：前臂肌电连续握力控制建档，见 `projects/emg-grip-force.md`。它取代混合接口系统成为个人项目槽位的当前内容；拟在关口 1 后与 Weinberg 谈，接回实验室的鼓手假肢线。状态：进行中（阶段 0）。
- 2026-12-03：TISMIR 论文已送外审。状态：进行中（同行评审中）。
- 2026-12-15：我告知有一篇稿件在 Scientific Reports 外审中；TISMIR 稿亦在外审。SR 那篇是哪一篇、何时送审，待我确认（仓库此前没有 SR 投稿记录）。若是 OpenMIIR 稿，需确认 RSOS 已撤稿或已被拒。
- 2026-12-15：确认 Scientific Reports 在审的是 OpenMIIR 稿。RSOS 状态待确认。
