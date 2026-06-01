---
name: plantuml-sequence-diagram
description: Generate a complete PlantUML sequence diagram (@startuml..@enduml) from a software project description (participants, messages, activation/lifelines, groups/branches/loops/par, notes, layout/style), following PlantUML sequence-diagram syntax.
---

# PlantUML Sequence Diagram Skill

> Source: https://plantuml.com/zh/sequence-diagram

## 0. Definitions

- Task: given a software engineering/project behavior description (modules/services/objects + interactions), produce a **PlantUML sequence diagram** (PlantUML text).
- “Complete diagram” means:
  - exactly one diagram block
  - includes `@startuml` and `@enduml`
  - renderable without syntax errors.

## 1. Scope (When To Use / Not Use)

### Use when

- The user asks to draw/convert/generate a **sequence diagram** (interaction timeline) in PlantUML.
- The user wants to understand code/project behavior via “who calls whom, in what order”, including conditions/loops/concurrency.

### Do not use when

- The user requests other UML diagram types (state/class/activity/component/etc).
- The user only wants explanation and explicitly does not want PlantUML output.

## 2. Inputs You Should Collect (Minimal)

Ask concise clarifying questions **only if missing information changes structure**; otherwise use conservative defaults.

- Scenario boundary:
  - entrypoint (API/CLI/job/event handler) and end condition
  - boundary (single service vs multi-service; include DB/cache/MQ?)
- Participants:
  - names, types (actor/boundary/control/entity/database/collections/queue/participant)
  - aliases for long or non-identifier names
  - desired ordering (or use `order`)
  - subsystem grouping (box) if helpful
- Message flow:
  - main happy path
  - error paths / retries / optional steps
  - async vs sync, parallelism if any
- Execution emphasis (optional):
  - where to show activation/lifelines
  - object creation/destruction moments
- Layout prefs (optional):
  - numbering (`autonumber`)
  - multi-page (`newpage`)
  - text alignment (`skinparam sequenceMessageAlign ...`)
  - footbox visibility (`hide footbox`)
  - style (`skinparam ...`, `lifelineStrategy`, `strictuml`)

If user provides no explicit start/end:
- Default start: the first externally-triggered message.
- Default end: the final stable “done/return/response” or the last meaningful side-effect.

## 3. Output Contract (Must Follow)

- Output exactly **one** fenced code block with language tag `plantuml`.
- The code block must contain exactly one diagram from `@startuml` to `@enduml`.
- The diagram must be renderable:
  - every opened block is closed (`end`, `end note`, `end ref`, `endhnote`, `endrnote`, `end box`, etc.)
- Avoid undefined identifiers:
  - every participant referenced should exist (declared or implicitly created)
- If names contain spaces/symbols/newlines, alias them:
  - `participant "Long Name" as LN`
- Prefer stable readable ASCII aliases.
- If assumptions are needed, include PlantUML comments:
  - `' ASSUMPTION: ...`

## 4. Construction Procedure (Deterministic)

1. Choose a single scenario boundary (one “story”).
2. Extract participants; normalize names; apply `as` aliases when needed.
3. Emit a skeleton:
   - `@startuml`
   - optional: `hide footbox`
   - optional: `autonumber ...`
4. Emit participant declarations (use type keywords where meaningful).
5. Emit message sequence:
   - main path first
   - then branches (`alt/else/end`), options (`opt/end`), loops (`loop/end`), parallel (`par/end` or teoz `&`)
6. Add activation/lifelines where it improves clarity:
   - `activate`, `deactivate`, `destroy`
   - nested activations and optional colors
   - or use shortcuts (`++`, `--`, `**`, `!!`)
   - or use `autoactivate on` + `return`
7. Add notes for key state/input/output.
8. Add separators (`== Step ==`), delays (`...`), spacing (`|||`) as needed.
9. If long, split pages with `newpage` (still one diagram).
10. Validate:
   - balanced blocks
   - no dangling activations (unless intentionally ended by `destroy`)
   - renderable PlantUML.

---

## 5. PlantUML Sequence-Diagram Patterns (Official Techniques, Complete)

> Each subsection contains: **Purpose** / **Key syntax** / **Reference example**.

### 5.1 基本示例 (Basic)

**Purpose:** quick messages without declaring participants.  
**Key syntax:** `->`, `-->`, `<-`, `<--`  
~~~plantuml
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: Another authentication Response
@enduml
~~~

### 5.2 声明参与者 (Declare participants)

**Purpose:** control shape/order/naming/color.  
**Key syntax:**
- `participant Name as Alias`
- `actor|boundary|control|entity|database|collections|queue`
- background color: `actor Bob #red`
~~~plantuml
@startuml
participant Participant as Foo
actor       Actor       as Foo1
boundary    Boundary    as Foo2
control     Control     as Foo3
entity      Entity      as Foo4
database    Database    as Foo5
collections Collections as Foo6
queue       Queue       as Foo7
Foo -> Foo1 : To actor
Foo -> Foo2 : To boundary
Foo -> Foo3 : To control
Foo -> Foo4 : To entity
Foo -> Foo5 : To database
Foo -> Foo6 : To collections
Foo -> Foo7 : To queue
@enduml
~~~

#### 5.2.1 `as` 重命名 + 长名字/换行 + 颜色

**Key syntax:** `participant "I have a really\nlong name" as L #99FF99`  
~~~plantuml
@startuml
actor Bob #red
participant Alice
participant "I have a really\nlong name" as L #99FF99
Alice->Bob: Authentication Request
Bob->Alice: Authentication Response
Bob->L: Log transaction
@enduml
~~~

#### 5.2.2 `order` 自定义显示顺序

**Key syntax:** `participant X order 10`  
~~~plantuml
@startuml
participant Last order 30
participant Middle order 20
participant First order 10
@enduml
~~~

### 5.3 多行定义参与者 (Multiline participant definition)

**Purpose:** structured participant label block.  
**Key syntax:** `participant X [ ... ]`  
~~~plantuml
@startuml
participant Participant [
    =Title
    ----
    ""打算""
]
participant Bob
Participant -> Bob
@enduml
~~~

### 5.4 在参与者中使用非字母 (Non-letter participant names)

**Purpose:** allow names like `Bob()`, with optional alias.  
**Key syntax:** quotes + `as`  
~~~plantuml
@startuml
Alice -> "Bob()" : Hello
"Bob()" -> "This is very\nlong" as Long
Long --> "Bob()" : ok
@enduml
~~~

### 5.5 给自己发消息 (Self message)

**Purpose:** internal call/recursion; multiline label with `\n`.  
~~~plantuml
@startuml
Alice -> Alice: This is a signal to self.\nIt also demonstrates\nmultiline \ntext
@enduml
~~~

### 5.6 文本对齐 (Text alignment)

**Purpose:** align message labels on arrows.  
**Key syntax:** `skinparam sequenceMessageAlign left|right|center|direction|reverseDirection`  
~~~plantuml
@startuml
skinparam sequenceMessageAlign right
Bob -> Alice : Request
Alice -> Bob : Response
@enduml
~~~

#### 5.6.1 让响应信息显示在箭头下面

**Key syntax:** `skinparam responseMessageBelowArrow true`  
~~~plantuml
@startuml
skinparam responseMessageBelowArrow true
Bob -> Alice : hello
Bob <- Alice : ok
@enduml
~~~

### 5.7 Change Actor style (stick/awesome/hollow)

**Purpose:** change actor appearance.  
**Key syntax:** `skinparam actorStyle awesome|hollow`  
~~~plantuml
@startuml
actor Alice
actor Bob
Alice -> Bob : stick man (default)
@enduml
~~~
~~~plantuml
@startuml
skinparam actorStyle awesome
actor Alice
actor Bob
Alice -> Bob : awesome
@enduml
~~~
~~~plantuml
@startuml
skinparam actorStyle hollow
actor Alice
actor Bob
Alice -> Bob : hollow
@enduml
~~~

### 5.8 改变箭头样式 (Arrow styles)

**Purpose:** lost message, half arrowhead, thin head, dotted body, circle head, bidirectional.  
**Key syntax examples:** `->x`, `-\`, `-/`, `->>`, `-//`, `--`, `->o`, `<->`  
~~~plantuml
@startuml
Bob ->x Alice : lost
Bob ->> Alice : thin head
Bob -\ Alice : bottom part
Bob //-- Alice : dotted
Bob ->o Alice : to o
Bob <-> Alice : bidirectional
@enduml
~~~

### 5.9 修改箭头颜色 (Arrow color)

**Key syntax:** `A -[#red]> B : msg`  
~~~plantuml
@startuml
Bob -[#red]> Alice : hello
Alice -[#0000FF]->Bob : ok
@enduml
~~~

### 5.10 对消息序列编号 (Autonumber)

**Purpose:** show step numbers; supports start/increment/format/stop/resume, hierarchical counters, and `%autonumber%`.  
**Key syntax:**
- `autonumber [start] [increment] ["format"]`
- `autonumber stop`
- `autonumber resume [increment] ["format"]`
- hierarchical: `autonumber 1.1.1`, `autonumber inc A`, `autonumber inc B`
- use value: `%autonumber%`
~~~plantuml
@startuml
autonumber 10 10 "<b>[000]"
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response

autonumber stop
Bob -> Alice : dummy

autonumber resume "<font color=red><b>Message 0  "
Bob -> Alice : Yet another authentication Request
Bob <- Alice : Yet another authentication Response

autonumber stop
Bob -> Alice : dummy

autonumber resume 1 "<font color=blue><b>Message 0  "
Bob -> Alice : Yet another authentication Request
Bob <- Alice : Yet another authentication Response
@enduml
~~~
~~~plantuml
@startuml
autonumber 1.1.1
Alice -> Bob: Authentication request
Bob --> Alice: Response

autonumber inc A
'Now we have 2.1.1
Alice -> Bob: Another authentication request
Bob --> Alice: Response

autonumber inc B
'Now we have 2.2.1
Alice -> Bob: Another authentication request
Bob --> Alice: Response
@enduml
~~~
~~~plantuml
@startuml
autonumber 10
Alice -> Bob
note right
  the %autonumber% works everywhere.
  Here, its value is ** %autonumber% **
end note
Bob --> Alice: //This is the response %autonumber%//
@enduml
~~~

### 5.11 页面标题、页眉和页脚 (title/header/footer)

**Key syntax:** `title`, `header`, `footer Page %page% of %lastpage%`  
~~~plantuml
@startuml
header Page Header
footer Page %page% of %lastpage%
title Example Title
Alice -> Bob : message 1
Alice -> Bob : message 2
@enduml
~~~

### 5.12 分割示意图 (Split with `newpage`)

**Key syntax:** `newpage` / `newpage some title\nline2`  
~~~plantuml
@startuml
Alice -> Bob : message 1
Alice -> Bob : message 2

newpage

Alice -> Bob : message 3
Alice -> Bob : message 4

newpage A title for the\nlast page

Alice -> Bob : message 5
Alice -> Bob : message 6
@enduml
~~~

### 5.13 组合消息 (Grouped messages)

**Purpose:** express branching/loops/parallel/critical/break/group; nesting allowed.  
**Key syntax:** `alt/else`, `opt`, `loop`, `par`, `break`, `critical`, `group ...`, end with `end`  
~~~plantuml
@startuml
Alice -> Bob: 认证请求
alt 成功情况
    Bob -> Alice: 认证接受
else 某种失败情况
    Bob -> Alice: 认证失败
    group 我自己的标签
        Alice -> Log : 开始记录攻击日志
        loop 1000次
            Alice -> Bob: DNS 攻击
        end
        Alice -> Log : 结束记录攻击日志
    end
else 另一种失败
   Bob -> Alice: 请重复
end
@enduml
~~~

### 5.14 次级分组标签 (Secondary group label)

**Key syntax:** `group Main [Sub] ... end`  
~~~plantuml
@startuml
Alice -> Bob: 认证请求
Bob -> Alice: 认证失败
group 我自己的标签 [我自己的标签2]
  Alice -> Log : 记录
end
@enduml
~~~

### 5.15 Partition across the entire width (`partition`)

**Purpose:** horizontally group messages across full width; teoz mode improves full-width grouping.  
**Key syntax:** `partition X ... end`, optionally `!pragma teoz true`  
~~~plantuml
@startuml
participant a

partition p1
b -> c: msg
c --> b: OK
note right: Some right note
end

partition p2
a -> b: msg
note left: Some left note
end
@enduml
~~~
~~~plantuml
@startuml
!pragma teoz true
participant a

partition p1
b -> c: msg
c --> b: OK
note right: Some right note
end

partition p2
a -> b: msg
note left: Some left note
end
@enduml
~~~

### 5.16 注释信息 (Notes after messages)

**Key syntax:** `note left: ...`, `note right: ...`, multiline `note ... end note`  
~~~plantuml
@startuml
Alice->Bob : hello
note left: this is a first note

Bob->Alice : ok
note right: this is another note

Bob->Bob : I am thinking
note left
a note
can also be defined
on several lines
end note
@enduml
~~~

### 5.17 其他的注释信息方式 (Note placement relative to participants)

**Key syntax:** `note left of`, `note right of`, `note over`, optional color `#aqua`, multiline with `end note`  
~~~plantuml
@startuml
participant Alice
participant Bob
note left of Alice #aqua
This is displayed
left of Alice.
end note

note right of Alice: This is displayed right of Alice.

note over Alice: This is displayed over Alice.

note over Alice, Bob #FFAAAA: This is displayed\n over Bob and Alice.

note over Bob, Alice
This is yet another
example of
a long note.
end note
@enduml
~~~

### 5.18 改变备注框的形状 (hnote/rnote)

**Key syntax:** `hnote ...` / `rnote ... endrnote` / multiline `endhnote`  
~~~plantuml
@startuml
caller -> server : conReq
hnote over caller : 空闲
caller <- server : conConf
rnote over server
 "r"是正方形
 "h"是六边形
endrnote
rnote over server
 多
 行
 文本
endrnote
hnote over caller
 多
 行
 文本
endhnote
@enduml
~~~

### 5.19 在多个参与者添加备注 (note across)

**Key syntax:** `note across: ...`, `hnote across: ...`  
~~~plantuml
@startuml
Alice->Bob:m1
Bob->Charlie:m2
note over Alice, Charlie: 创建跨越所有参与者的备注的旧方法：\n ""note over //FirstPart, LastPart//"".
note across: 新方法：\n""note across""
Bob->Alice
hnote across: 跨越所有参与者的备注。
@enduml
~~~

### 5.20 在同一级对齐多个备注 (`/`)

**Key syntax:** prefix a note with `/` to align it at same level  
~~~plantuml
@startuml
note over Alice : Alice的初始状态
note over Bob : Bob的初始状态
Bob -> Alice : hello
@enduml
~~~
~~~plantuml
@startuml
note over Alice : Alice的初始状态
/ note over Bob : Bob的初始状态
Bob -> Alice : hello
@enduml
~~~

### 5.21 Creole 和 HTML (Formatting)

**Purpose:** rich text in participants/messages/notes and HTML-like tags.  
~~~plantuml
@startuml
participant Alice
participant "The **Famous** Bob" as Bob
Alice -> Bob : hello --there--
... Some ~~long delay~~ ...
Bob -> Alice : ok
note left
  This is **bold**
  This is //italics//
  This is ""monospaced""
  This is --stroked--
  This is __underlined__
  This is ~~waved~~
end note
note right of Alice
  This is <back:cadetblue><size:18>displayed</size></back>
end note
note over Alice, Bob
  <w:#FF33FF>This is hosted</w> by <img:sourceforge.jpg>
end note
@enduml
~~~

### 5.22 分隔符 (Separators with `==`)

**Key syntax:** `== Step ==`  
~~~plantuml
@startuml
== 初始化 ==
Alice -> Bob: 认证请求
Bob --> Alice: 认证响应

== 重复 ==
Alice -> Bob: 认证请求
Alice <-- Bob: 认证响应
@enduml
~~~

### 5.23 引用 (References with `ref over`)

**Key syntax:** `ref over A, B : label` and multiline `end ref`  
~~~plantuml
@startuml
participant Alice
actor Bob

ref over Alice, Bob : init

Alice -> Bob : hello

ref over Bob
  This can be on
  several lines
end ref
@enduml
~~~

### 5.24 延迟 (Delay with `...`)

**Key syntax:** `...` or `...text...`  
~~~plantuml
@startuml
Alice -> Bob: 认证请求
...
Bob --> Alice: 认证响应
...5分钟后...
Bob --> Alice: 再见！
@enduml
~~~

### 5.25 文本换行 (Manual `\n` and `maxMessageSize`)

**Key syntax:** `\n` in label; `skinparam maxMessageSize N`  
~~~plantuml
@startuml
skinparam maxMessageSize 50
participant a
participant b
a -> b :这\n一条\n是\n手动换行
a -> b :this is a very long message on several words
@enduml
~~~

### 5.26 Message text spans beyond the involved participants (`sequenceMessageSpan` on teoz)

**Key syntax:** `!pragma teoz true` + `!pragma sequenceMessageSpan true`  
~~~plantuml
@startuml
!pragma teoz true
!pragma sequenceMessageSpan true

ParticipantNumber1 -> ParticipantNumber2 : this is a very long message that is very long
ParticipantNumber1 -> ParticipantNumber1 : this is a very long message that is very long
ParticipantNumber2 -> ParticipantNumber3 : foo2
@enduml
~~~

### 5.27 空间 (Spacing with `|||` and `||nn||`)

**Key syntax:** `|||` or `||45||`  
~~~plantuml
@startuml
Alice -> Bob: message 1
Bob --> Alice: ok
|||
Alice -> Bob: message 2
Bob --> Alice: ok
||45||
Alice -> Bob: message 3
Bob --> Alice: ok
@enduml
~~~

### 5.28 生命线的激活与撤销 (activate/deactivate/destroy + nested + autoactivate)

**Key syntax:** `activate X`, `deactivate X`, `destroy X`, optional activation color `activate X #FFBBBB`  
~~~plantuml
@startuml
participant User

User -> A: DoWork
activate A
A -> B: << createRequest >>
activate B

B -> C: DoWork
activate C
C --> B: WorkDone
destroy C

B --> A: RequestCreated
deactivate B

A -> User: Done
deactivate A
@enduml
~~~
~~~plantuml
@startuml
participant User

User -> A: DoWork
activate A #FFBBBB

A -> A: Internal call
activate A #DarkSalmon
A -> B: << createRequest >>
activate B

B --> A: RequestCreated
deactivate B
deactivate A
A -> User: Done
deactivate A
@enduml
~~~
**Auto-activation (requires `return`):**  
~~~plantuml
@startuml
autoactivate on
alice -> bob : hello
bob -> bob : self call
bill -> bob #005500 : hello from thread 2
bob -> george ** : create
return done in thread 2
return rc
bob -> george !! : delete
return success
@enduml
~~~

### 5.29 返回 (Return)

**Key syntax:** `return [label]` returns to the point that caused the most recent activation  
~~~plantuml
@startuml
Bob -> Alice : hello
activate Alice
Alice -> Alice : some action
return bye
@enduml
~~~

### 5.30 创建参与者 (create)

**Key syntax:** `create X` before first received message to emphasize creation  
~~~plantuml
@startuml
Bob -> Alice : hello

create Other
Alice -> Other : new

create control String
Alice -> String
note right : You can also put notes!

Alice --> Bob : ok
@enduml
~~~

### 5.31 激活、撤销和创建的快捷语法 (`++ -- ** !!`)

**Key syntax:**
- `++` activate target (optionally add `#color`)
- `--` deactivate source
- `**` create target instance
- `!!` destroy target instance
- can combine: `--++` etc
~~~plantuml
@startuml
alice -> bob ++ : hello
bob -> bob ++ : self call
bob -> bib ++  #005500 : hello
bob -> george ** : create
return done
return rc
bob -> george !! : delete
return success
@enduml
~~~
~~~plantuml
@startuml
alice   ->  bob     ++   : hello1
bob     ->  charlie --++ : hello2
charlie --> alice   --   : ok
@enduml
~~~
~~~plantuml
@startuml
alice -> bob   --++ #gold: hello
bob   -> alice --++ #gold: you too
alice -> bob   --: step1
alice -> bob   : step2
@enduml
~~~

### 5.32 进入和发出消息 (Incoming/outgoing with `[` and `]`)

**Purpose:** focus on a slice; show arrows entering/leaving diagram.  
**Key syntax:** `[-> A`, `[<- A`, `A ->]`, `A <-]`  
~~~plantuml
@startuml
[-> A: DoWork

activate A

A -> A: Internal call
activate A

A ->] : << createRequest >>
A<--] : RequestCreated
deactivate A
[<- A: Done
deactivate A
@enduml
~~~

### 5.33 缩短的进入信息与发出信息箭头 (Short arrows with `?`)

**Key syntax:** `?-> X`, `X ->?`  
~~~plantuml
@startuml
?-> Alice    : ""?->""\n**short** to actor1
[-> Alice    : ""[->""\n**from start** to actor1
[-> Bob      : ""[->""\n**from start** to actor2
?-> Bob      : ""?->""\n**short** to actor2
Alice ->]    : ""->]""\nfrom actor1 **to end**
Alice ->?    : ""->?""\n**short** from actor1
Alice -> Bob : ""->"" \nfrom actor1 to actor2
@enduml
~~~

### 5.34 锚点和持续时间 (Anchors and duration, teoz)

**Key syntax:** `!pragma teoz true`, `{start}`, `{end}`, `{start} <-> {end} : label`  
~~~plantuml
@startuml
!pragma teoz true

{start} Alice -> Bob : start doing things during duration
Bob -> Max : something
Max -> Bob : something else
{end} Bob -> Alice : finish

{start} <-> {end} : some time
@enduml
~~~

### 5.35 构造类型和圈点 (Stereotypes and “spots”)

**Key syntax:**
- `participant X << Stereo >>`
- `participant Y << (C,#ADD1B2) Label >>`
- `skinparam guillemet false` to change stereotype brackets rendering
~~~plantuml
@startuml
participant "Famous Bob" as Bob << Generated >>
participant Alice << (C,#ADD1B2) Testable >>

Bob->Alice: First message
@enduml
~~~
~~~plantuml
@startuml
skinparam guillemet false
participant "Famous Bob" as Bob << Generated >>
participant Alice << (C,#ADD1B2) Testable >>
Bob->Alice: First message
@enduml
~~~
~~~plantuml
@startuml
participant Bob << (C,#ADD1B2) >>
participant Alice << (C,#ADD1B2) >>
Bob->Alice: First message
@enduml
~~~

### 5.36 Position of the stereotypes (`stereotypePosition`)

**Key syntax:** `skinparam stereotypePosition top|bottom`  
~~~plantuml
@startuml
skinparam stereotypePosition top
participant A<<st1>>
participant B<<st2>>
A --> B : stereo test
@enduml
~~~
~~~plantuml
@startuml
skinparam stereotypePosition bottom
participant A<<st1>>
participant B<<st2>>
A --> B : stereo test
@enduml
~~~

### 5.37 更多标题信息 (More title options)

**Key syntax:**
- creole in title: `title __Simple__ **communication** example`
- newline in title with `\n`
- multiline title: `title ... end title`
~~~plantuml
@startuml
title __Simple__ **communication** example
Alice -> Bob: Authentication Request
Bob -> Alice: Authentication Response
@enduml
~~~
~~~plantuml
@startuml
title __Simple__ communication example\non several lines
Alice -> Bob: Authentication Request
Bob -> Alice: Authentication Response
@enduml
~~~
~~~plantuml
@startuml
title
 <u>Simple</u> communication example
 on <i>several</i> lines and using <font color=red>html</font>
 This is hosted by <img:sourceforge.jpg>
end title

Alice -> Bob: Authentication Request
Bob -> Alice: Authentication Response
@enduml
~~~

### 5.38 包裹参与者 (box / end box)

**Key syntax:** `box "Title" #Color ... end box`  
~~~plantuml
@startuml
box "Internal Service" #LightBlue
participant Bob
participant Alice
end box
participant Other

Bob -> Alice : hello
Alice -> Other : hello
@enduml
~~~

### 5.39 移除脚注 (hide footbox)

**Key syntax:** `hide footbox`  
~~~plantuml
@startuml
hide footbox
title Footer removed
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
@enduml
~~~

### 5.40 外观参数 (skinparam)

**Purpose:** change fonts/colors/shape/thickness; can be set inline, in included files, or via CLI/ANT config.  
**Key syntax examples:** `sequenceArrowThickness`, `roundcorner`, `maxmessagesize`, `sequenceParticipant underline`, `backgroundColor`, `handwritten`, `skinparam sequence { ... }`  
~~~plantuml
@startuml
skinparam sequenceArrowThickness 2
skinparam roundcorner 20
skinparam maxmessagesize 60
skinparam sequenceParticipant underline

actor User
participant "First Class" as A
participant "Second Class" as B
participant "Last Class" as C

User -> A: DoWork
activate A
A -> B: Create Request
activate B
B -> C: DoWork
activate C
C --> B: WorkDone
destroy C
B --> A: Request Created
deactivate B
A --> User: Done
deactivate A
@enduml
~~~
~~~plantuml
@startuml
skinparam backgroundColor #EEEBDC
skinparam handwritten true

skinparam sequence {
  ArrowColor DeepSkyBlue
  ActorBorderColor DeepSkyBlue
  LifeLineBorderColor blue
  LifeLineBackgroundColor #A9DCDF
  ParticipantBorderColor DeepSkyBlue
  ParticipantBackgroundColor DodgerBlue
  ParticipantFontName Impact
  ParticipantFontSize 17
  ParticipantFontColor #A9DCDF
  ActorBackgroundColor aqua
  ActorFontColor DeepSkyBlue
  ActorFontSize 17
  ActorFontName Aapex
}

actor User
participant "First Class" as A
participant "Second Class" as B
participant "Last Class" as C
User -> A: DoWork
@enduml
~~~

### 5.41 填充区设置 (ParticipantPadding / BoxPadding)

**Key syntax:** `skinparam ParticipantPadding N`, `skinparam BoxPadding N`  
~~~plantuml
@startuml
skinparam ParticipantPadding 20
skinparam BoxPadding 10
box "Foo1"
  participant Alice1
  participant Alice2
end box
box "Foo2"
  participant Bob1
  participant Bob2
end box
Alice1 -> Bob1 : hello
Alice1 -> Out : out
@enduml
~~~

### 5.42 附录：箭头类型大全 (Complete arrow type list)

> Use these arrow syntaxes exactly as shown.

**普通箭头 (Normal arrows):**  
`->`, `->>`, `-\`, `-\\`, `-/`, `-//`, `->x`, `x->`, `o->`, `->o`, `o->o`, `<->`, `o<->o`, `x<->x`, `->>o`, `-\o`, `-\\o`, `-/o`, `-//o`, `x->o`

**进入信息 (Incoming, use `[`):**  
`[->`, `[->>`, `[-\`, `[-\\`, `[-/`, `[-//`, `[->x`, `[x->`, `[o->`, `[->o`, `[o->o`, `[<->`, `[o<->o`, `[x<->x`, `[->>o`, `[-\o`, `[-\\o`, `[-/o`, `[-//o`, `[x->o`

**发出信息 (Outgoing, use `]`):**  
`->]`, `->>]`, `-\]`, `-\\]`, `-/]`, `-//]`, `->x]`, `x->]`, `o->]`, `->o]`, `o->o]`, `<->]`, `o<->o]`, `x<->x]`, `->>o]`, `-\o]`, `-\\o]`, `-/o]`, `-//o]`, `x->o]`

**缩短进入信息 (Short incoming, use `?` prefix):**  
`?->`, `?->>`, `?-\`, `?-\\`, `?-/`, `?-//`, `?->x`, `?x->`, `?o->`, `?->o`, `?o->o`, `?<->`, `?o<->o`, `?x<->x`, `?->>o`, `?-\o`, `?-\\o`, `?-/o`, `?-//o`, `?x->o`

**缩短发出信息 (Short outgoing, use `?` suffix):**  
`->?`, `->>?`, `-\?`, `-\\?`, `-/?`, `-//?`, `->x?`, `x->?`, `o->?`, `->o?`, `o->o?`, `<->?`, `o<->o?`, `x<->x?`, `->>o?`, `-\o?`, `-\\o?`, `-/o?`, `-//o?`, `x->o?`

### 5.43 特定外观参数 (lifelineStrategy + strictuml)

**lifelineStrategy:** `nosolid` (default, dashed) or `solid`  
~~~plantuml
@startuml
skinparam lifelineStrategy nosolid
Bob -> Alice : hello
Alice -> Bob : ok
@enduml
~~~
~~~plantuml
@startuml
skinparam lifelineStrategy solid
Bob -> Alice : hello
Alice -> Bob : ok
@enduml
~~~

**style strictuml:** strict UML arrowhead style  
~~~plantuml
@startuml
skinparam style strictuml
Bob -> Alice : hello
Alice -> Bob : ok
@enduml
~~~

### 5.44 隐藏孤立参与者 (hide unlinked)

**Key syntax:** `hide unlinked` hides participants not linked by messages  
~~~plantuml
@startuml
participant Alice
participant Bob
participant Carol

Alice -> Bob : hello
@enduml
~~~
~~~plantuml
@startuml
hide unlinked
participant Alice
participant Bob
participant Carol

Alice -> Bob : hello
@enduml
~~~

### 5.45 给分组信息着色 (Colored group headers)

**Key syntax:** `alt#Color1 #Color2 Label` and `else #Color Label`  
~~~plantuml
@startuml
Alice -> Bob: Authentication Request
alt#Gold #LightBlue Successful case
    Bob -> Alice: Authentication Accepted
else #Pink Failure
    Bob -> Alice: Authentication Rejected
end
@enduml
~~~

### 5.46 Mainframe

**Key syntax:** `mainframe ...`  
~~~plantuml
@startuml
mainframe This is a **mainframe**
Alice->Bob : Hello
@enduml
~~~

### 5.47 Slanted or odd arrows (`(nn)` shift option)

**Purpose:** slant arrows by shifting endpoints; `nn` is pixel shift.  
**Availability:** only after v1.2022.6beta+  
**Key syntax:** `A ->(10) B`, `A (10)<- B`, can combine with activation shortcuts  
~~~plantuml
@startuml
A ->(10) B: text 10
B ->(10) A: text 10
A (10)<- B: text 10
@enduml
~~~
~~~plantuml
@startuml
A ->(40) B++: Rq
B -->(20) A--: Rs
@enduml
~~~

### 5.48 并行信息（使用 teoz） (`&`)

**Key syntax:** `!pragma teoz true` then prefix a parallel line with `&`  
~~~plantuml
@startuml
!pragma teoz true
Alice -> Bob : hello
& Bob -> Charlie : hi
@enduml
~~~

---

## 6. Code-to-Diagram Mapping Tips (For Project Understanding)

- Participants (recommended mapping):
  - external user/system → `actor`
  - API/controller/handler → `boundary`
  - service/usecase/orchestrator → `control`
  - domain object/entity → `entity`
  - DB → `database`
  - cache/collection-like store → `collections`
  - queue/broker/topic → `queue`
  - other components/services → `participant`
- Calls:
  - sync function/RPC call → `A -> B : call()`
  - response/return value → `B --> A : result` or use `return result`
  - async publish/enqueue → often `->>` (visual hint), plus notes for eventual handling
- Branching & structure:
  - `if/else` → `alt/else/end`
  - optional step → `opt/end`
  - retry/iteration → `loop/end`
  - concurrency → `par/end` or teoz `&`
- Focus of execution:
  - `activate/deactivate` or `++/--` shortcuts
  - object lifecycle → `create`, `destroy` or `**/!!`

## 7. Interaction Style (Constraints)

- Keep clarifying questions minimal (<= 5), only when they affect structure/correctness.
- If user spec is partial, produce best-effort and mark assumptions with PlantUML comments.
- Prefer simple syntax unless user requests advanced rendering.