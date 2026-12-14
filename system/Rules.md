---
Type: "concept"
Subtype: "rules"
Status: "active"
Reviewed: ""
---
# 一件事只维护一处

这份文件是归档判断的唯一依据。人和 agent 用同一套规则。规则没覆盖的情况，先记进 `inbox/`，不要临场发明新目录。

## 1. 新信息放哪里

| 进来的东西 | 放哪 | 判断标准 |
|---|---|---|
| 有交付物、有截止日 | `tasks/`（Subtype: assignment） | 交了会被评的东西 |
| 没有交付物，只是要做的动作 | `tasks/`（Subtype: task） | 报名、找老师问、交材料 |
| 老师/同学的原话、评分、错题 | `feedback/` | 是证据，不是我写的东西 |
| 课堂内容、学科结构 | `courses/` | 会按课程和单元累积 |
| 多步、有终点 | `projects/` | 说得出「做完」是什么样 |
| 每学期/每周固定担的责任 | `areas/` | 没有终点，只有周期 |
| 可反复用的材料 | `resources/` | 明年还想翻出来 |
| 班会、面谈、小组会 | `meetings/` | 当场说了什么 |
| 现在确定的事实和约束 | `current-state/` | 会过时，必须带 AsOf |
| 关于人的索引 | `people/` | 角色和关系，不写隐私 |
| 拿不准 | `inbox/` | 周五再分 |

同一份输入可产生来源证据与行动，但正文不重复复制：需要追踪的行动放 `tasks/`，反馈原文留 `feedback/`，任务页链接依据。跨课程复用的材料放 `resources/`。主题导航、当前状态与历史依据职责不同，彼此链接本身不算重复。

## 2. 什么时候改，什么时候新建

先用 `SourceSystem + TaskID` 精确定位，同一身份只维护一页。没有平台 ID 时，核对 `Term + Course + AssignmentCode`，结合标题和来源确认；标题相似只产生候选。多个候选、身份缺失或来源冲突时先放 `inbox/` 待核实，不合并、不猜测。

仅在确认是独立交付物或独立事件、且已有记录不覆盖它时新建。相同任务即使已完成、改名、换日期或再次被提及也更新原页。跨课程或学期的重复作业要核实新的身份，不能只凭换学期新建。

其余一律改原页：

- **截止日变了**：核实来源后更新 `Due`；精确时间另填 `DueTime` 与 `TimeZone`，不丢失时区。追加变更时间、字段、旧值、新值和来源链接。标题及任务身份不动，不新建第二条。未知值留空，冲突先核实。
- **状态变了**：改 `Status:`，追加一行变更记录。状态词只有 `Todo / Doing / Submitted / Graded / Done / Dropped`。
- **结论变了**：旧结论保留，新结论另起一行并标 `superseded by 新日期`。不改写历史。
- **提议不是决定**。只有我本人说了「就这么办」，才写进「已确认」。

## 3. 属性与类型

本骨架使用以下 `Type` 子集：`note · project · person · meeting · source · concept · analysis · event · diary`。业务细分填 `Subtype`，不要把目录名直接当 Type。

这些是文件输入约定，不保证任何 GBrain 版本或 schema 的解析结果。接入索引前先核对目标 schema，接入后读回页面类型、正文与链接；文件声明合法仍可能被目录映射或解析器归错类。共享骨架不包含索引配置或运行验证。

| 目录 | Type | Subtype |
|---|---|---|
| `tasks/` | note | assignment / task |
| `feedback/` | source | feedback |
| `courses/` | note | course / unit / session |
| `projects/` | project | — |
| `areas/` | note | area |
| `resources/` | note | resource |
| `meetings/` | meeting | class-meeting / group / talk |
| `current-state/` | note | current-state |
| `people/` | person | — |
| `inbox/` | note | capture |

日期语义：`Date` 发生日，`Due` 截止日，`When` 我动手的日子，`AsOf` 核对日，`Assigned` 布置日，`Submitted` 提交日。一律 `YYYY-MM-DD`，未知留空，不猜。

## 4. 命名与链接

- 作业：`YYYY-MM-DD 课程 作业名`（日期是**首次布置日**，不是截止日——所以截止变更不影响文件名）。
- 课程/单元：`课程名 - 单元名`。
- 会议：`YYYY-MM-DD 会议名`。
- 一页至少链两处：所属课程 + 工作台或来源。改页时补链，不删旧链。

## 5. 信息边界

- 不写别人的成绩、联系方式、健康、家庭、纪律细节。代号也可能识别到人。
- 自己的分数只写区间和失分点，不写排名。
- 不写密码、token、cookie、学号。
- 学校资料只在获准位置处理；未获授权的云端、模型和索引服务不得接触记录。
- 分享或提交时从空目录挑材料，从不交用过的整库。私人审核细节不放进共享 README。

## 6. 每周一次的自检

- 对账先固定来源、时间窗口、时区和状态范围，再比较 `SourceSystem + TaskID` 集合及各任务的截止与状态。未来 7 天到期不能与全部剩余任务直接比较；数量相同不代表条目相同。无 ID 的条目人工核实。
- 同一任务身份出现多页时先报告候选并核对来源，获批后整理；同名不等于同一件事。
- 工作台摘要由任务页派生，刷新后填写 `AsOf`；没有自动刷新程序时由人或获授权的代理维护。
- 每页 `Type` 符合文件约定；接入索引后另核对实际解析类型。

[[system/My Role|角色]] · [[system/README|这次改了什么]] · [[Dashboard|工作台]]
