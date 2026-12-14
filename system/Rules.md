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

两个位置都像的时候，按这个顺序判：**有截止日 → `tasks/`；别人说的 → `feedback/`；只有我能用 → `resources/`。**

## 2. 什么时候改，什么时候新建

只有三种情况新建：
1. 库里搜不到同课程的同名或同编号页。
2. 上一件事已经 Done，且有独立证据（不是「又提了一次」）。
3. 换学期或换课程。

其余一律改原页：

- **截止日变了**：只改 `Due:`，在「变更记录」追加一行 `- 2026-12-14 来源：12-20 → 12-22（旧值保留）`。**标题里的日期不动**，不新建第二条。
- **状态变了**：改 `Status:`，追加一行变更记录。状态词只有 `Todo / Doing / Submitted / Graded / Done / Dropped`。
- **结论变了**：旧结论保留，新结论另起一行并标 `superseded by 新日期`。不改写历史。
- **提议不是决定**。只有我本人说了「就这么办」，才写进「已确认」。

## 3. 属性与类型

`Type` 只能填这些：`note · project · person · meeting · source · concept · analysis · event · diary`。
写 `task`、`people`、`idea`、`todo` 不会报错，但引擎会**静默**把它归成 `concept`——我上一版库就是这么坏掉的，所以这行必须守。

| 目录 | Type | Subtype |
|---|---|---|
| `tasks/` | note | assignment / task |
| `feedback/` | source | comment / score / correction |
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
- 分享或提交时从空目录挑材料，从不交用过的整库。

## 6. 每周一次的自检

- `Dashboard` 的「最近 7 天到期」条数 ≈ 云谷课堂剩余任务条数。差值只能是「还没建页的新任务」，有别的差值就是漏更新。
- `tasks/` 里同课程同名的页出现两条 → 违规，合并掉并留一行变更记录。
- 每页 `Type` 都在词表里。

[[system/My Role|角色]] · [[system/README|这次改了什么]] · [[Dashboard|工作台]]
