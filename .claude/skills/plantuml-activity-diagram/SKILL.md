---
name: plantuml-activity-diagram
description: Convert a software engineering project (repo/code) or a behavior description into a complete PlantUML Activity Diagram using the NEW/BETA activity-diagram syntax. Output a single renderable diagram (@startuml..@enduml) with best-effort structure (actions, if/switch/loops, fork/split, connectors, swimlanes, grouping/partitions, notes, colors, styles, SDL/UML stereotypes).
---

# PlantUML Activity Diagram (New Syntax / Beta) Skill

## 0. Definitions

- Task: Given a **codebase (工程项目)** or a **behavior/workflow description**, produce a **PlantUML Activity Diagram** text using the **new/beta activity syntax** (not legacy).
- “Complete diagram” means:
  - Exactly one diagram
  - Includes `@startuml` and `@enduml`
  - Is immediately renderable by PlantUML
- “Project → Activity Diagram” means: turn the code’s *control-flow + major responsibilities* into an understandable **high-level flow**.

## 1. Scope (When To Use / Not Use)

### Use when
- The user wants to understand a codebase via:
  - request lifecycle (HTTP handler → service → DB)
  - job/worker pipeline
  - CLI command flow
  - stateful workflows expressed as branches/loops
  - concurrency/parallel tasks
- The user asks for PlantUML activity diagram, flowchart-like output, or “把工程转成活动图”.

### Do not use when
- The user requests another diagram type (sequence/class/component/state).
- The user explicitly wants the **legacy** activity syntax.
- The user only wants textual explanation and does not want PlantUML output.

## 2. Inputs You Should Collect (Minimal)

Ask clarifying questions only if missing info would change the diagram’s structure:

1) **Entry point(s)** (one is enough):
   - main executable / CLI command / HTTP route / job trigger / message consumer
2) **Scope depth**:
   - high-level (recommended default) vs deep (per function)
3) **Focus path**:
   - “from Controller to DB”, or “from Kafka consumer to external API”, etc.
4) Optional: **Actors/Swimlanes**:
   - UI / API / Service / DB / External Provider

If no repo is available:
- Ask for a short description of the main flow OR infer from provided code snippets.

Default assumptions if unspecified:
- Choose 1 primary entry (most obvious main/handler).
- Produce a **high-level** diagram (10–40 actions).
- Use swimlanes only if actors are clear; otherwise use partitions by module.

## 3. Output Contract (Must Follow)

- Output exactly **one** fenced code block with language tag `plantuml`.
- The code block must contain exactly one activity diagram from `@startuml` to `@enduml`.
- Use **new/beta** syntax (examples below).
- If assumptions are needed, record them as PlantUML comments:
  - `' ASSUMPTION: ...`
- Avoid syntax ambiguity:
  - Use `start` + `stop/end` unless user wants open flow.
  - Close blocks properly (`endif`, `endswitch`, `end fork/end merge`, `end split`, `end group`, `}`).
- Keep identifiers simple; use readable labels; add Creole formatting only when helpful.

## 4. Construction Procedure (Deterministic)

### 4.1 Convert project/code to a flow (best-effort)
1) Identify entry point(s):
   - Main/CLI: `main()`, `cmd.Run`, etc.
   - Web: router → controller/handler
   - Worker: queue/topic consumer loop
2) Extract the **happy path** first:
   - validate → parse → call service → persist → return
3) Add major branches:
   - auth/permission checks
   - validation errors
   - external API failures/retries
4) Add loops where they matter:
   - polling loops, retry loops, batch iteration
5) Add concurrency:
   - parallel requests, fan-out tasks, async dispatch
6) Decide structure:
   - **Swimlanes** if there are multiple actors/systems
   - **Partitions** if you want grouping by module/subsystem
   - **Connectors** if you need reuse/merge points
7) Add notes for key invariants and hazards:
   - “idempotent”, “transaction boundary”, “timeout”, “must close resource”
8) Validate:
   - One diagram, closed blocks, readable flow, no missing `@enduml`.

### 4.2 Mapping heuristics (code → diagram primitives)
- Function call / major step → `:Action;`
- `if/else` → `if (...) then (...) ... else (...) ... endif`
- `switch/case` → `switch (...) case (...) ... endswitch`
- `while/for` → `while (...) ... endwhile` OR `repeat ... repeat while (...)`
- “break loop” → `break` (only inside loops)
- “terminate branch” → `kill` or `detach`
- “parallel tasks start/end” → `fork/fork again/end fork` or `end merge`
- “multiple alternative flows, then continue” → connectors `(A)` or `label/goto` (experimental)
- “no arrow heads / just lines” → `skinparam ArrowHeadColor none`
- “style/theme” → `<style> ... </style>` (optional)

## 5. Reference Library (New/Beta Syntax Patterns)

> Format per technique:
> - **Intent**
> - **Reference keywords**
> - **Minimal syntax**
> - **Example**

### 5.1 Simple Actions (colon form)
- Intent: basic steps
- Reference keywords: `: ... ;` implicit linking
- Syntax: `:Action label;`
~~~plantuml
@startuml
:Hello world;
:This is defined on
several **lines**;
@enduml
~~~
(Ref: “简单的行动”) 

### 5.2 Simple Actions as List (`-` or `*`)
- Intent: quick linear flow without `:...;`
- Reference keywords: `- Action`, `* Action`, nested `**`
- Syntax:
  - `- Action 1`
  - `* Action 1` (supports nesting levels)
~~~plantuml
@startuml
- Action 1
- Action 2
- Action 3
@enduml
~~~
~~~plantuml
@startuml
<style>
element {MinimumWidth 150}
</style>
* Action 1
** Sub-Action 1.1
** Sub-Action 1.2
*** Sub-Action 1.2.1
* Action 2
@enduml
~~~
(Ref: “Other simple action (defined as a list)”) 

### 5.3 Start / Stop / End
- Intent: explicit begin/end
- Reference keywords: `start`, `stop`, `end`
~~~plantuml
@startuml
start
:Step 1;
:Step 2;
stop
@enduml
~~~
~~~plantuml
@startuml
start
:Step 1;
end
@enduml
~~~
(Ref: “开始/停止/结束”) 

### 5.4 If / Else / ElseIf (3 syntaxes)
- Intent: branching conditions
- Reference keywords: `if`, `then`, `else`, `elseif`, `endif`, `is`, `equals`
- Syntax options:
  - `if (cond) then (yes) ... else (no) ... endif`
  - `if (x?) is (value) then ... else ...`
  - `if (x?) equals (value) then ... else ...`
~~~plantuml
@startuml
start
if (Graphviz installed?) then (yes)
  :process all\ndiagrams;
else (no)
  :process only __sequence__ and __activity__ diagrams;
endif
stop
@enduml
~~~
~~~plantuml
@startuml
if (color?) is (<color:red>red) then
  :print red;
else
  :print not red;
endif
@enduml
~~~
~~~plantuml
@startuml
if (counter?) equals (5) then
  :print 5;
else
  :print not 5;
endif
@enduml
~~~
(Ref: “条件”) 

### 5.5 Multiple ElseIf: Horizontal vs Vertical
- Intent: many branches; improve readability
- Reference keywords: `elseif`, `!pragma useVerticalIf on`
- Syntax:
  - default: horizontal
  - vertical: `!pragma useVerticalIf on`
~~~plantuml
@startuml
!pragma useVerticalIf on
start
if (condition A) then (yes)
  :A;
elseif (condition B) then (yes)
  :B;
elseif (condition C) then (yes)
  :C;
else (none)
  :Default;
endif
stop
@enduml
~~~
(Ref: “几个测试（垂直模式）”) 

### 5.6 Switch / Case
- Intent: multi-way decision
- Reference keywords: `switch`, `case`, `endswitch`
~~~plantuml
@startuml
start
switch (测试?)
case (条件 A)
  :Text 1;
case (条件 B)
  :Text 2;
case (条件 C)
  :Text 3;
endswitch
stop
@enduml
~~~
(Ref: “Switch判断 [switch, case, endswitch]”) 

### 5.7 Stop vs Kill vs Detach (terminate)
- Intent:
  - `stop/end`: terminate whole diagram
  - `kill/detach`: terminate a branch/activity path
- Reference keywords: `stop`, `kill`, `detach`
~~~plantuml
@startuml
if (条件?) then
  :错误;
  stop
endif
#palegreen:行为;
@enduml
~~~
~~~plantuml
@startuml
if (条件?) then
  #pink:错误;
  kill
endif
#palegreen:行为;
@enduml
~~~
~~~plantuml
@startuml
if (条件?) then
  #pink:错误;
  detach
endif
#palegreen:行为;
@enduml
~~~
(Ref: “条件判断和终止 [kill, detach]”) 

### 5.8 Repeat Loop (+ backward)
- Intent: do-while loop
- Reference keywords: `repeat`, `repeat while`, `backward`
- Notes: `backward:` inserts a global backward action when returning to loop start
~~~plantuml
@startuml
start
repeat
  :读取数据;
  :生成图片;
repeat while (更多数据?)
stop
@enduml
~~~
~~~plantuml
@startuml
start
repeat :foo作为开始标注;
  :读取数据;
  :生成图片;
backward:这是一个后撤行为;
repeat while (更多数据?)
stop
@enduml
~~~
(Ref: “重复循环”) 

### 5.9 While Loop (+ label on endwhile + hidden arrows for infinite loop)
- Intent: pre-condition loop
- Reference keywords: `while`, `endwhile`, `is`, `-[hidden]->`
~~~plantuml
@startuml
start
while (data available?)
  :read data;
  :generate diagrams;
endwhile
stop
@enduml
~~~
~~~plantuml
@startuml
while (check filesize ?) is (not empty)
  :read file;
endwhile (empty)
:close file;
@enduml
~~~
~~~plantuml
@startuml
:Step 1;
if (condition1) then
  while (loop forever)
    :Step 2;
  endwhile
  -[hidden]->
  detach
else
  :end normally;
  stop
endif
@enduml
~~~
(Ref: “while循环”) 

### 5.10 Break Loop
- Intent: break out of `repeat`/`while`
- Reference keywords: `break`
~~~plantuml
@startuml
start
repeat
  :测试某事;
  if (发生错误?) then (没有)
    #palegreen:好的;
    break
  endif
  ->not ok;
  :弹窗 "文本过长错误";
repeat while (某事发生文本过长错误?) is (是的) not (不是)
->//合并步骤//;
:弹窗 "成功！";
stop
@enduml
~~~
(Ref: “打断循环 [break]”) 

### 5.11 Label / Goto (Experimental)
- Intent: reuse a shared activity / manual merge
- Reference keywords: `label`, `goto`, (experimental)
~~~plantuml
@startuml
title Point two queries to same activity\nwith `goto`
start
if (Test Question?) then (yes)
  'space label only for alignment
  label sp_lab0
  label sp_lab1
  'real label
  label lab
  :shared;
else (no)
  if (Second Test Question?) then (yes)
    label sp_lab2
    goto sp_lab1
  else
    :nonShared;
  endif
endif
:merge;
@enduml
~~~
(Ref: “Goto和标签处理 [label, goto]”) 

### 5.12 Fork (Parallel) + End Fork / End Merge
- Intent: parallel branches
- Reference keywords: `fork`, `fork again`, `end fork`, `end merge`
- Notes:
  - `end fork` keeps UML join semantics
  - `end merge` merges without strict join semantics
~~~plantuml
@startuml
start
fork
  :行为 1;
fork again
  :行为 2;
end fork
stop
@enduml
~~~
~~~plantuml
@startuml
start
fork
  :行为 1;
fork again
  :行为 2;
fork again
  :行为 3;
end merge
stop
@enduml
~~~
(Ref: “并行处理 [fork, fork again, end fork, end merge]”) 

### 5.13 Fork: `end fork {or}` / `end fork {and}`
- Intent: annotate join semantics
- Reference keywords: `end fork {或}`, `end fork {和}`
~~~plantuml
@startuml
start
fork
  :行为 A;
fork again
  :行为 B;
end fork {或}
stop
@enduml
~~~
~~~plantuml
@startuml
start
fork
  :行为 A;
fork again
  :行为 B;
end fork {和}
stop
@enduml
~~~
(Ref: “end fork 标注”) 

### 5.14 Split (Alternative / multi-path handling)
- Intent: split flow into multiple branches (often alternatives)
- Reference keywords: `split`, `split again`, `end split`
~~~plantuml
@startuml
start
split
  :A;
split again
  :B;
split again
  :C;
split again
  :a;
  :b;
end split
:D;
end
@enduml
~~~
(Ref: “分割处理”) 

### 5.15 Split: Input Split (multi-entry) with hidden arrows
- Intent: multiple entry points into a split
- Reference keywords: `-[hidden]->`
~~~plantuml
@startuml
split
  -[hidden]->
  :A;
split again
  -[hidden]->
  :B;
split again
  -[hidden]->
  :C;
end split
:D;
@enduml
~~~
(Ref: “输入分割 (多个入口)”) 

### 5.16 Split: Output Split (multi-exit) with kill/detach
- Intent: multiple termination points from a split
- Reference keywords: `kill`, `detach`
~~~plantuml
@startuml
start
split
  :A;
  kill
split again
  :B;
  detach
split again
  :C;
  kill
end split
@enduml
~~~
(Ref: “输出分割 (多个结束点)”) 

### 5.17 Notes (floating + block + note on backward + note in partition)
- Intent: annotate steps/constraints
- Reference keywords: `note right`, `note left`, `floating note`, `end note`
~~~plantuml
@startuml
start
:foo1;
floating note left: This is a note
:foo2;
note right
  This note is on several
  //lines// and can
  contain <b>HTML</b>
  ====
  * Calling the method ""foo()"" is prohibited
end note
stop
@enduml
~~~
~~~plantuml
@startuml
start
repeat :Enter data;
:Submit;
backward :Warning;
note right: Note
repeat while (Valid?) is (No) not (Yes)
stop
@enduml
~~~
~~~plantuml
@startuml
start
partition "**process** HelloWorld" {
  note
    This is my note
    ----
    //Creole test//
  end note
  :Ready;
  :HelloWorld(i)>;
  :Hello-Sent;
}
@enduml
~~~
(Ref: “注释”) 

### 5.18 Colors on Activities + Gradients
- Intent: highlight phases / categories
- Reference keywords: `#Color:Action;`, gradients `#red/white`, `#blue\green`
~~~plantuml
@startuml
start
:开始处理;
#HotPink:读取配置文件
这些文件应该在此处编辑;
#AAAAAA:结束处理;
@enduml
~~~
~~~plantuml
@startuml
start
partition #red/white test分片 {
  #blue\green:test活动;
}
@enduml
~~~
(Ref: “改变颜色”) 

### 5.19 No Arrow Heads (line-only connectors)
- Intent: show flow with lines but no arrows
- Reference keywords: `skinparam ArrowHeadColor none`
~~~plantuml
@startuml
skinparam ArrowHeadColor none
start
:Hello world;
:This is on defined on
several **lines**;
stop
@enduml
~~~
(Ref: “无箭头连接线”) 

### 5.20 Arrow Labels + Arrow Styling (color/dashed/dotted/bold)
- Intent: annotate transitions, highlight paths
- Reference keywords:
  - `-> text`
  - `-[#color]->`
  - `dashed`, `dotted`, `bold`
~~~plantuml
@startuml
:foo1;
-> You can put text on arrows;
if (test) then
  -[#blue]->
  :foo2;
  -[#green,dashed]-> The text can
  also be on several lines
  and **very** long...;
  :foo3;
else
  -[#black,dotted]->
  :foo4;
endif
-[#gray,bold]->
:foo5;
@enduml
~~~
(Ref: “箭头”) 

### 5.21 Simple Colored Arrow with `link`
- Intent: color the next arrow simply
- Reference keywords: `link #blue`
~~~plantuml
@startuml
:a;
link #blue
:b;
@enduml
~~~
(Ref: “Simple colored arrow [link]”) 

### 5.22 Multiple Colored Arrow
- Intent: multi-colored arrow segments
- Reference keywords:
  - `-[#red;#green;#orange;#blue]->`
  - `skinparam colorArrowSeparationSpace 1`
~~~plantuml
@startuml
skinparam colorArrowSeparationSpace 1
start
-[#red;#green;#orange;#blue]->
if(a?)then(yes)
  -[#red]->
  :activity;
  -[#red]->
  if(c?)then(yes)
    -[#maroon,dashed]->
  else(no)
    -[#red]->
    if(b?)then(yes)
      -[#maroon,dashed]->
    else(no)
      -[#blue,dashed;dotted]->
      :do a;
      -[#red]->
      :do b;
      -[#red]->
    endif
    -[#red;#maroon,dashed]->
  endif
  -[#red;#maroon,dashed]->
elseif(e?)then(yes)
  -[#green]->
  :activity;
else(no)
  -[#blue,dashed;dotted]->
endif
stop
@enduml
~~~
(Ref: “Multiple colored arrow”) 

### 5.23 Connector Nodes (reuse merge points)
- Intent: jump/merge via connector labels
- Reference keywords: `(A)`, `(B)`, ...
~~~plantuml
@startuml
start
:Some activity;
(A)
detach
(A)
:Other activity;
@enduml
~~~
(Ref: “连接器(Connector)”) 

### 5.24 Colored Connectors
- Intent: highlight connectors
- Reference keywords: `#blue:(B)` connector coloring
~~~plantuml
@startuml
start
:下面的连接器
应该是蓝色;
#blue:(B)
:下一个连接器应该
看起来应该是
深绿色;
#green:(G)
stop
@enduml
~~~
(Ref: “连接器颜色”) 

### 5.25 Grouping Blocks (group)
- Intent: visual grouping of steps
- Reference keywords: `group ... end group`
~~~plantuml
@startuml
start
group 初始化分组
  :read config file;
  :init internal variable;
end group
group 运行分组
  :wait for user interaction;
  :print information;
end group
stop
@enduml
~~~
(Ref: “组合(grouping)”) 

### 5.26 Partitions (partition) + colored partition + link in partition title
- Intent: group by subsystem/module; optional color; optional hyperlink
- Reference keywords: `partition Name { ... }`, `partition #lightGreen "Title" {}`, `partition "[[url title]]" { ... }`
~~~plantuml
@startuml
start
partition 初始化分区 {
  :read config file;
  :init internal variable;
}
partition 运行分区 {
  :wait for user interaction;
  :print information;
}
stop
@enduml
~~~
~~~plantuml
@startuml
start
partition #lightGreen "Input Interface" {
  :read config file;
  :init internal variable;
}
partition Running {
  :wait for user interaction;
  :print information;
}
stop
@enduml
~~~
~~~plantuml
@startuml
start
partition "[[http://plantuml.com partition_name]]" {
  :read doc. on [[http://plantuml.com plantuml_website]];
  :test diagram;
}
end
@enduml
~~~
(Ref: “分区”) 

### 5.27 Package / Rectangle / Card blocks
- Intent: alternative grouping visuals
- Reference keywords: `package`, `rectangle`, `card`, `floating note`
~~~plantuml
@startuml
start
group 分组
  :Activity;
end group
floating note: 分组备注

partition 分区 {
  :Activity;
}
floating note: 分区备注

package 包 {
  :Activity;
}
floating note: 包备注

rectangle 矩形 {
  :Activity;
}
floating note: 矩形备注

card 卡片式 {
  :Activity;
}
floating note: 卡片式备注
end
@enduml
~~~
(Ref: “分组, 分区, 包, 矩形 或 卡片式”) 

### 5.28 Swimlanes (Actors / Systems)
- Intent: show responsibility boundaries
- Reference keywords:
  - `|Lane|`
  - colored lane header: `|#AntiqueWhite|Lane|`
  - alias form: `|[#color|]alias| title`
~~~plantuml
@startuml
|Swimlane1|
start
:foo1;
|#AntiqueWhite|Swimlane2|
:foo2;
:foo3;
|Swimlane1|
:foo4;
|Swimlane2|
:foo5;
stop
@enduml
~~~
~~~plantuml
@startuml
|#palegreen|f| fisherman
|c| cook
|#gold|e| eater
|f|
start
:go fish;
|c|
:fry fish;
|e|
:eat fish;
stop
@enduml
~~~
(Ref: “泳道(Swimlanes)”) 

### 5.29 Detach / Kill to remove arrows (general)
- Intent: disconnect/terminate flow segments without completing join
- Reference keywords: `detach`, `kill`
~~~plantuml
@startuml
:start;
fork
  :foo1;
  :foo2;
fork again
  :foo3;
  detach
endfork
if (foo4) then
  :foo5;
  detach
endif
:foo6;
detach
:foo7;
stop
@enduml
~~~
~~~plantuml
@startuml
:start;
fork
  :foo1;
  :foo2;
fork again
  :foo3;
  kill
endfork
if (foo4) then
  :foo5;
  kill
endif
:foo6;
kill
:foo7;
stop
@enduml
~~~
(Ref: “分离(detach)”) 

### 5.30 Emoji as Action (icon stereotype)
- Intent: compact, visual steps
- Reference keywords: `<<icon>>`, `:<:emoji:>;`
~~~plantuml
@startuml
while (<:cloud_with_rain:>)
  :<:umbrella:>; <<icon>>
endwhile
-<<icon>><:closed_umbrella:>
@enduml
~~~
(Ref: “Emoji as action (with icon stereotype)”) 

### 5.31 SDL Shapes (stereotypes)
- Intent: render actions with SDL semantics (input/output/procedure/etc.)
- Reference keywords: `<<input>>`, `<<output>>`, `<<procedure>>`, `<<load>>`, `<<save>>`, `<<continuous>>`, `<<task>>`
~~~plantuml
@startuml
start
:SDL Shape;
:input; <<input>>
:output; <<output>>
:procedure; <<procedure>>
:load; <<load>>
:save; <<save>>
:continuous; <<continuous>>
:task; <<task>>
end
@enduml
~~~
(Ref: “SDL（规范和描述语言）”) 

### 5.32 UML Shapes (stereotypes)
- Intent: UML action/object nodes rendering
- Reference keywords:
  - `<<object>>`, `<<objectSignal>>`
  - `<<acceptEvent>>`, `<<timeEvent>>`
  - `<<sendSignal>>`, `<<trigger>>`
~~~plantuml
@startuml
:action;
:object; <<object>>

:ObjectNode
typed by signal; <<objectSignal>>

:AcceptEventAction
without TimeEvent trigger; <<acceptEvent>>

:SendSignalAction; <<sendSignal>>

:Trigger; <<trigger>>

:AcceptEventAction
with TimeEvent trigger; <<timeEvent>>
@enduml
~~~
(Ref: “UML Shape (with UML stereotype)”) 

### 5.33 Condition Style (how decision is drawn)
- Intent: change decision rendering style
- Reference keywords: `skinparam conditionStyle inside|diamond|InsideDiamond|foo1`
~~~plantuml
@startuml
skinparam conditionStyle inside
start
repeat
  :act1;
  :act2;
repeatwhile (<b>end)
:act3;
@enduml
~~~
~~~plantuml
@startuml
skinparam conditionStyle diamond
start
repeat
  :act1;
  :act2;
repeatwhile (<b>end)
:act3;
@enduml
~~~
~~~plantuml
@startuml
skinparam conditionStyle InsideDiamond
start
repeat
  :act1;
  :act2;
repeatwhile (<b>end)
:act3;
@enduml
~~~
(Ref: “判断的样式”) 

### 5.34 Condition End Style (how branches re-join)
- Intent: change the “endif” join style
- Reference keywords: `skinparam ConditionEndStyle diamond|hline`
~~~plantuml
@startuml
skinparam ConditionEndStyle diamond
:A;
if (decision) then (yes)
  :B1;
else (no)
  :B2;
endif
:C;
@enduml
~~~
~~~plantuml
@startuml
skinparam ConditionEndStyle hline
:A;
if (decision) then (yes)
  :B1;
else (no)
  :B2;
endif
:C;
@enduml
~~~
(Ref: “判断的结束样式”) 

### 5.35 Global Style Block (`<style>`)
- Intent: control visual rendering without per-node color spam
- Reference keywords: `<style>`, `activityDiagram { ... }`, `diamond {}`, `arrow {}`, `partition {}`, `note {}`, `document {}`
~~~plantuml
@startuml
<style>
activityDiagram {
  BackgroundColor #33668E
  BorderColor #33668E
  FontColor #888
  FontName arial
  diamond {
    BackgroundColor #ccf
    LineColor #00FF00
    FontColor green
    FontName arial
    FontSize 15
  }
  arrow {
    FontColor gold
    FontName arial
    FontSize 15
  }
  partition {
    LineColor red
    FontColor green
    RoundCorner 10
    BackgroundColor PeachPuff
  }
  note {
    FontColor Blue
    LineColor Navy
    BackgroundColor #ccf
  }
}
document {
  BackgroundColor transparent
}
</style>

start
:init;
-> test of color;
if (color?) is (<color:red>red) then
  :print red;
else
  :print not red;
  note right: no color
endif
partition End {
  :end;
}
-> this is the end;
end
@enduml
~~~
(Ref: “使用 sytle 定义 (全局) 样式”) 

### 5.36 Creole / HTML Creole in Actions
- Intent: rich text labels and icons
- Reference keywords: `**bold**`, `//italics//`, `<b>`, `<color:...>`, `<&icon>`, `<:emoji:>`
~~~plantuml
@startuml
:Creole:
  wave: ~~wave~~
  bold: **bold**
  italics: //italics//
  monospaced: ""monospaced""
  underlined: __underlined__;
:HTML Creole:
  Blue: <color:blue>Blue
  Orange: <back:orange>Orange background
  big: <size:20>big;
:Graphic:
  OpenIconic: account-login <&account-login>
  Emoji: <:calendar:> Calendar;
@enduml
~~~
(Ref: “Creole on Activity”) 

## 6. Interaction Style (Constraints)

- Keep clarifying questions minimal (<= 5), only when they change structure.
- Prefer producing a best-effort diagram with explicit assumptions in comments.
- When converting a repo:
  - Start with a single “main flow” diagram.
  - Use partitions/swimlanes to stay readable.
  - Avoid dumping every function; summarize at “meaningful step” granularity.

## 7. Default Output Template (Recommended)

When nothing else is specified, start from:

~~~plantuml
@startuml
' ASSUMPTION: ...
start
:Identify entrypoint;
partition "Module/Layer" {
  :Main happy path step;
  if (error?) then (yes)
    :Handle error;
    stop
  else (no)
  endif
}
stop
@enduml
~~~

## 8. Quality Checklist (Before Responding)

- [ ] Exactly one `@startuml ... @enduml`
- [ ] New/beta activity syntax used
- [ ] Blocks properly closed (`endif`, `endswitch`, `end fork/end merge`, `end split`, `end group`, `}`)
- [ ] Flow is readable, not overly detailed
- [ ] Assumptions recorded as comments
- [ ] Uses swimlanes/partitions when it improves comprehension