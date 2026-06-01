---
name: plantuml-timing-diagram
description: Convert a software engineering project (codebase, architecture notes, logs/traces, tests) into a complete PlantUML Timing Diagram (@startuml..@enduml) by extracting key components/signals, states/values, timestamps (absolute/relative/anchored), messages, constraints, highlights, and annotations using PlantUML timing-diagram syntax.
---

# PlantUML Timing Diagram Skill (for codebase → timing diagram)

## 0. Definitions

- **Task**: Given a software project (repo) + a target scenario (e.g., “a request path”, “startup”, “sync loop”, “IPC/queue flow”), produce a **PlantUML Timing Diagram** that helps humans understand behavior over time.
- **Complete diagram**: Must be self-contained and renderable: contains exactly one `@startuml` … `@enduml`.
- **Signal / participant**: One horizontal lane in the timing diagram (e.g., service, thread, state machine, bus, boolean flag, clock, analog metric).

## 1. Scope (When To Use / Not Use)

### Use when
- The user wants to **understand code behavior over time**: state transitions, data validity windows, handshakes, retries/backoff, async queues, timeouts/SLA, boot sequences, polling loops, protocol bits.
- The user can provide (or the repo contains) at least one of:
  - logs with timestamps or durations
  - traces/spans
  - tests that imply ordering/time
  - a clear, ordered narrative of events

### Do not use when
- The user wants **a UML sequence diagram** (message-only) without timing constraints.
- The repo has **no scenario** and no timing/order hints, and the user explicitly refuses assumptions.

## 2. Inputs You Should Collect (Minimal)

Ask **only if missing info changes the structure**; otherwise assume sensible defaults and record assumptions inside PlantUML comments (`'`).

Minimal inputs:
1. **Scenario** (choose one): “startup”, “HTTP request”, “job lifecycle”, “stream processing window”, “protocol exchange”, etc.
2. **Time base** preference:
   - relative ticks (ms-like numbers): `@0, @+50, ...` (default)
   - dates/times: `@YYYY/MM/DD`, `@H:MM:SS`
   - clock cycles: `@clk*0, @clk*1, ...`
3. **Granularity**: coarse (phases) / medium / fine (signals + buses + flags).
4. **Key components** to include/exclude (optional; default = top 3–8 most important).

If the user gives none:
- Default scenario: **main request path** (entrypoint → core logic → persistence/IO → response) or **startup path** (init → ready).
- Default time base: **relative** with `@0` and `@+Δ`.

## 3. Output Contract (Must Follow)

- Output exactly **one** fenced code block with language tag `plantuml`.
- The code block must contain exactly **one** timing diagram:
  - begins with `@startuml`
  - ends with `@enduml`
- Put assumptions **inside the diagram** as PlantUML comments:
  - `'<ASSUMPTION> ...`
- Ensure:
  - all declared participants are used consistently
  - no duplicate `@enduml`
  - aliases are ASCII-friendly; quote display names when needed:
    - `robust "Long Name" as LN`

## 4. Construction Procedure (Deterministic, Repo-Aware)

1. **Select the scenario**  
   - If user gave a scenario: use it.
   - Else infer from repo entrypoints (README, main(), controllers, workers, cron, consumer loops).

2. **Extract candidate signals**
   - Services/modules/threads → usually `robust`
   - Data payload/bus/value over time → `concise`
   - Boolean flags/enables/valid bits → `binary`
   - Periodic loop/heartbeat/polling → `clock`
   - Continuous metric (voltage, temperature, load) → `analog`

3. **Decide timeline definition mode**
   - By time (most common): `@0`, `@100`, `@+50` …
   - By signal blocks: `@ServiceA` then its timepoints
   - By clock cycles: declare a clock, then `@clk*n`

4. **Choose a time scale**
   - If you have real timestamps: keep absolute time/date.
   - If only ordering/durations: use relative time with `@+Δ`.
   - If durations are unknown: use **fuzzy** or **hidden** spans.

5. **Emit skeleton**
   - `@startuml`
   - (optional) `scale ... as ... pixels`
   - (optional) `hide time-axis` / `manual time-axis`
   - participant declarations
   - initial states (before first `@...`) if helpful

6. **Populate events**
   - State/value changes with `X is ...` at timepoints.
   - Messages/markers with `A -> B : ...` (optionally with timed endpoints).
   - Constraints with `<->` arrows between timepoints.
   - Highlights for important windows.
   - Notes for explanations (only on `concise` participants).

7. **Validate**
   - Consistent participant names/aliases.
   - Timeline monotonicity unless intentionally using negative time.
   - Use `{hidden}` / `{-}` / `{a,b}` correctly.
   - Close with exactly one `@enduml`.

---

## 5. Timing Diagram Technique Reference Library (AI-friendly)

> Use these as building blocks. Each technique includes: **When**, **How**, **Template**.

### 5.1 Declare participants (signal types)

**When**: You need lanes with different semantics (state machine, data value, boolean, periodic clock, continuous value).  
**How**: Declare with keywords: `robust`, `concise`, `binary`, `clock`, `analog`.

**Templates**
~~~plantuml
@startuml
robust  "Service A" as SA
concise "Payload"  as P
binary  "Flag"     as F
clock   "clk"      as clk with period 50
analog  "Metric"   as M
@enduml
~~~

**Clock options**: `with period <N>`, optional `pulse <N>`, optional `offset <N>`.
~~~plantuml
@startuml
clock "clk0" as C0 with period 50
clock "clk1" as C1 with period 50 pulse 15 offset 10
@enduml
~~~

### 5.2 Initial state (before the first timepoint)

**When**: You want lanes to start in meaningful states.  
**How**: Write `X is <state>` before any `@...`.

~~~plantuml
@startuml
robust "Worker" as W
W is Initializing
@0
W is Idle
@enduml
~~~

### 5.3 Define the timeline by time (most common)

**When**: You can list events in chronological order.  
**How**: Use `@<time>` blocks; then set states/values.

~~~plantuml
@startuml
robust "API" as API
@0
API is Idle
@100
API is Processing
@300
API is Waiting
@enduml
~~~

### 5.4 Define the timeline by participant blocks

**When**: It’s easier to describe each component’s evolution separately.  
**How**: Start a block with `@<Alias>` and then list timepoints inside.

~~~plantuml
@startuml
robust "API" as API
robust "DB"  as DB

@API
0     is Idle
+100  is Processing
+200  is Waiting

@DB
0     is Idle
+250  is Querying
+100  is Idle
@enduml
~~~

### 5.5 Define the timeline by clock cycles

**When**: Your system is cycle-based (hardware/protocol/RT loop).  
**How**: Declare a `clock` then reference `@clk*<n>`.

~~~plantuml
@startuml
clock "clk" as clk with period 50
binary "EN" as EN

@clk*0
EN is low
@clk*1
EN is high
@clk*2
EN is low
@enduml
~~~

### 5.6 Relative time (`@+` / `@-`) and negative time

**When**: You know deltas more than absolute times, or you need to show “before t=0”.  
**How**: `@+Δ` moves forward; `@-Δ` moves backward; `@-200` is allowed.

~~~plantuml
@startuml
robust "Stage" as S
@0
S is A
@+100
S is B
@-50
S is A
@enduml
~~~

### 5.7 Anchor points (named timestamps)

**When**: You want reusable named times (phase boundaries, write/read windows).  
**How**:
- Define: `@10 as :phase1`
- Use: `@:phase1`, `@:phase1+5`, `@:phase1-2`

~~~plantuml
@startuml
binary "EN" as EN
@0  as :start
@10 as :en_high

@:start
EN is low
@:en_high
EN is high
@:en_high+5
EN is low
@enduml
~~~

**Decimal anchors**: allowed (e.g., `@5.5`, `@:en_high+1.2`).
~~~plantuml
@startuml
binary "EN" as EN
@5.5 as :en_high
@:en_high+1.2
EN is high
@enduml
~~~

### 5.8 Scaling (time unit → pixels)

**When**: You need readable spacing (especially for long timelines).  
**How**: `scale <timeUnits> as <pixels> pixels`

~~~plantuml
@startuml
scale 100 as 50 pixels
concise "User" as U
@U
0 is Waiting
+500 is OK
@enduml
~~~

**Note**: When using absolute time/date, 1 unit is treated as 1 second; scale accordingly.

### 5.9 Hide time-axis / manage labels

**Hide axis**
~~~plantuml
@startuml
hide time-axis
concise "Bus" as B
B is {hidden}
@B
0 is "0x00"
+10 is "0xFF"
@enduml
~~~

**Manual labels** (labels only when states change)
~~~plantuml
@startuml
manual time-axis
use date format "yy-MM"
scale 31536000 as 40 pixels
concise "Version" as V
@1992/06/30
V is 1.0
@1997/03/04
V is 1.1
@enduml
~~~

### 5.10 Dates / time-of-day and date formatting

**When**: You have real calendar dates or wall-clock times.  
**How**:
- Date: `@2019/07/02`
- Time: `@1:15:00`
- Format: `use date format "YY-MM-dd"`

~~~plantuml
@startuml
use date format "YY-MM-dd"
robust "Service" as S
@2019/07/02
S is Idle
@2019/07/04
S is Busy
@enduml
~~~

### 5.11 State/value colors (and line colors)

**When**: You want emphasis for states or segments.  
**How**:
- Add color after state: `X is State #pink`
- Some contexts accept `#BgColor;line:LineColor`

~~~plantuml
@startuml
concise "User" as U
@0
U is Idle #LightCyan;line:Aqua
@100
U is Waiting #Gold
@enduml
~~~

### 5.12 Fuzzy / ambiguous states (multiple possible values)

**When**: The code/logs don’t uniquely determine a state in a period.  
**How**: Use braces: `X is {A,B}`. Works for robust/binary too.

~~~plantuml
@startuml
robust "FSM" as F
F has Idle,Run,Error
@0
F is Idle
@100
F is {Run,Error} #SlateGrey
@200
F is Run
@enduml
~~~

### 5.13 Hidden states / gaps (`{-}` and `{hidden}`)

**When**: You want to omit a span or show “not displayed/unknown”.  
**How**:
- `{-}` for a gap-like hidden span
- `{hidden}` for a hidden state segment

~~~plantuml
@startuml
concise "User" as U
@0
U is {-}
@100
U is A1
@200
U is {-}
@300
U is {hidden}
@400
U is A3
@enduml
~~~

### 5.14 Add markers / messages (events on the timeline)

**When**: You want to label an interaction at a timepoint.  
**How**:
- Inside a time block: `A -> B : Label`
- Timed arrival/end: `A -> B@350 : Label2`
- You can also target explicit timepoints: `A@t1 -> B@t2 : Label`

~~~plantuml
@startuml
robust "Client" as C
robust "Server" as S
@100
C -> S : request()
@300
C -> S@350 : request2()  ' arrives later / ends later
@enduml
~~~

### 5.15 Constraints / durations (time constraint arrows)

**When**: You need to show “must be within X”, latency, setup/hold, SLA windows.  
**How**:
- Between times: `@t1 <-> @t2 : {duration}`
- From signal at time: `Sig@t1 <-> @t2 : label`
- Between two signals+times: `A@t1 -> B@t2 : label` (also usable for constraints)

~~~plantuml
@startuml
robust "WB" as WB
@WB
0   is Idle
+50 is Proc.
WB@0 <-> @50 : {50 ms lag}
@200 <-> @+150 : {150 ms}
@enduml
~~~

### 5.16 Highlight windows (important periods)

**When**: You want to visually mark phases (write/read window, retry window, outage).  
**How**:
- `highlight t1 to t2 #Color : caption`
- With line color: `#Gold;line:DimGrey`
- With anchors: `highlight :a to :b #Color:Label`

~~~plantuml
@startuml
robust "Worker" as W
@0
W is Idle
@200
W is Busy
@450
W is Idle
highlight 200 to 450 #Gold;line:DimGrey : Busy window
@enduml
~~~

### 5.17 Notes (only on concise participants)

**When**: You need textual explanation attached to a time.  
**How**: `note top of <conciseAlias> : ...` (use `\n` for new lines)

~~~plantuml
@startuml
concise "Bus" as B
@0
B is "0x00"
@10
B is "0xFF"
note top of B : write begins\nthen data stable
@enduml
~~~

### 5.18 Add title/header/footer/legend/caption

~~~plantuml
@startuml
Title Some title
header: Some header
footer: Some footer
legend
Key:
- Idle
- Busy
end legend
caption Some caption

robust "Service" as S
@0
S is Idle
@enduml
~~~

### 5.19 Styles (global) and per-line coloring via style classes

**Global style** (`<style> ... </style>`)
~~~plantuml
@startuml
<style>
timingDiagram {
  document {
    BackGroundColor SandyBrown
  }
  constraintArrow {
    LineStyle 2-1
    LineThickness 3
  }
}
</style>
robust "S" as S
@0
S is Idle
@enduml
~~~

**Style classes** and applying with stereotypes `<<class>>`
~~~plantuml
@startuml
<style>
timingDiagram {
  .red  { LineColor red }
  .blue { LineColor blue; LineThickness 5 }
}
</style>
binary "In1"  as I1
binary "In2"  as I2 <<blue>>
binary "Out1" as O1 <<red>>
@0
I1 is low
I2 is high
O1 is low
@enduml
~~~

### 5.20 Compact layout

**Global compact mode**
~~~plantuml
@startuml
mode compact
robust "A" as A
robust "B" as B
@0
A is Idle
B is Idle
@enduml
~~~

**Per-participant compact**
~~~plantuml
@startuml
compact robust "A" as A
robust "B" as B
@0
A is Idle
B is Idle
@enduml
~~~

### 5.21 Analog scaling and customization

**Scaling** (default 0..max vs explicit min..max)
~~~plantuml
@startuml
analog "V" between 350 and 450 as V
@0
V is 350
@100
V is 450
@enduml
~~~

**Customize ticks and height**
~~~plantuml
@startuml
analog "VCC" between -4.5 and 6.5 as VCC
VCC ticks num on multiple 3
VCC is 200 pixels height
@0
VCC is 3
@3
VCC is 6
@enduml
~~~

### 5.22 Robust state ordering + labels (`has ...`)

**When**: Robust signals should show states in a desired vertical order, and optionally map labels.  
**How**:
- `rate has high,low,none`
- `rate has "35 gpm" as high`

~~~plantuml
@startuml
robust "Flow" as rate
rate has "35 gpm" as high
rate has "15 gpm" as low
rate has "0 gpm"  as none
@0
rate is high
@5
rate is none
@enduml
~~~

### 5.23 Annotate a state with a comment (`state: comment`)

**When**: You want per-point explanation (e.g., protocol bits).  
**How**: `Sig is value: comment`

~~~plantuml
@startuml
binary "D" as D
@-1
D is high: start
@0
D is low: bit0
@1
D is high: bit1
@0 <-> @1 : bit time
@enduml
~~~

---

## 6. Codebase → Timing Diagram Mapping Heuristics (Practical)

Use these mapping rules unless the user requests otherwise:

1. **Choose lanes**
   - Each major runtime entity (service/thread/actor) → `robust`
   - Each key data object/value (payload, cache key, buffer) → `concise`
   - Each gate/enable/valid/ready signal → `binary`
   - Each periodic scheduler/heartbeat → `clock`

2. **Choose states**
   - Prefer small stable vocabularies: `Idle`, `Processing`, `Waiting`, `Retrying`, `Done`, `Error`.
   - For robust signals, optionally declare allowed states via `has ...`.

3. **Choose timepoints**
   - Prefer actual timestamps from logs/traces.
   - Else infer relative ordering and assign deltas:
     - synchronous call: +5..+20
     - IO: +50..+300
     - backoff/retry: +100..+1000
   - If unknown, use:
     - fuzzy: `{A,B}`
     - hidden span: `{hidden}` or `{-}`

4. **Represent interactions**
   - Event markers: `A -> B : label`
   - Delayed arrival: `A -> B@t2 : label`
   - Constraints: `<->` between timepoints to show latency budgets / setup-hold / SLA.

5. **Make it readable**
   - Add `scale ...` if the diagram is too dense/too sparse.
   - Use `highlight` for phases.
   - Use `note top/bottom of` for key rationale (on `concise` lanes only).
   - Consider `mode compact` for many lanes.

---

## 7. Interaction Style (Constraints)

- Ask at most **3** clarifying questions, only if structure would change:
  - scenario, time base, and which components to include.
- Otherwise: produce a best-effort diagram and encode assumptions with `'` comments.
- Prefer **one diagram** that tells a coherent story over exhaustive coverage of the entire repo.

## 8. Common Pitfalls (Avoid)

- Duplicate `@enduml` (output only once).
- Overloading the diagram with too many lanes; keep 3–12 lanes unless user requests more.
- Mixing absolute dates and relative `@+` without anchors—use anchors to keep it consistent.
- Putting `note top/bottom of` on non-`concise` lanes (notes are limited to `concise` participants).