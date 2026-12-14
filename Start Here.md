---
Type: "note"
Subtype: "guide"
Reviewed: ""
---
# 从这里开始

一个新库 5 分钟能跑起来的最小步骤。别想着一次把过去的资料搬完。

## 1. 先改三处占位
- `system/My Role.md`：学期、课程、固定复盘时间。
- `Dashboard.md`：把「今天」换成你真要做的事。
- `inbox/Capture.md`：确认这个随手记格式你还愿意用。不愿意就改成你的。

## 2. 认一次门
新信息进来，先问三个问题，答案在 `system/Rules.md`：
1. 有没有交付物和截止日？有 → `tasks/`。
2. 是不是别人给我的原话或评分？是 → `feedback/`。
3. 是不是可反复用的材料？是 → `resources/`。

三个都不是 → 记进 `inbox/`，周五再分，不要临场发明新目录。

## 3. 建第一页
复制 `system/Templates/模板 - 作业.md` 到 `tasks/`，命名 `YYYY-MM-DD 课程 作业名`。
先记录 SourceSystem 与 TaskID，再填 Course、Term、Due、Status 和 Source；没有平台 ID 时记录 AssignmentCode 并核实身份。未知留空，多个候选先问。

## 4. 跑一次变更
找一件真的改过截止日期的作业，按 `system/Workflows/作业与截止.md` 按来源系统与任务 ID 找到原页，更新 `Due`（含已知时间与时区）并追加变更时间、旧值、新值和来源链接。
如果你顺手建了第二条任务页，说明规则没被遵守——回去读第二遍。

## 用 agent 的时候
- 先让它读 `system/My Role.md` 和 `system/Rules.md`，再让它干活。
- 三个硬要求：写入前先说路径；能改现有页就不新建；删、改名、跨目录移动前必须问。

下一步：[[system/Rules|归档规则]] · [[system/Workflows/作业与截止|作业与截止]] · [[Dashboard|工作台]]
