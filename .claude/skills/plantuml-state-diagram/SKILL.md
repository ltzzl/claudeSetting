---
name: plantuml-state-diagram
description: Generate a complete PlantUML state diagram (@startuml..@enduml) from a user description (states, transitions, guards/actions, nesting, choice/fork/join/history), following PlantUML state-diagram syntax.
---

# PlantUML State Diagram (State Machine) Skill

## 0. Definitions

- Let the task be: given a textual system behavior description, produce a **PlantUML state diagram**.
- A "complete" diagram means: it is **self-contained**, includes `@startuml` and `@enduml`, and is ready to render.

## 1. Scope (When To Use / Not Use)

### Use when

- The user asks to *draw/convert/generate* a **state diagram** (state machine / lifecycle / workflow states) in PlantUML.
- The user provides states + transitions, or a narrative that can be mapped into states and events.

### Do not use when

- The user requests other UML diagram types (sequence/class/activity/component, etc.).
- The user only wants conceptual explanation and does not want PlantUML output.

## 2. Inputs You Should Collect (Minimal)

Ask concise clarifying questions **only if missing information changes the structure** (otherwise choose conservative defaults):

- States: names, which are composite (nested), and which are terminal.
- Start state: initial transition from `[*]`.
- Events/triggers on transitions (optional but preferred).
- Guards and actions (optional): `[guard]` and `/ action`.
- Parallelism/concurrency (if any): fork/join or orthogonal regions.
- History requirements (if any): shallow `[H]` or deep `[H*]`.

If the user provides no explicit start/end:
- Default: pick a single initial state and a single final `[*]` based on the narrative (or ask 1 question).

## 3. Output Contract (Must Follow)

- Output exactly **one** fenced code block with language tag `plantuml`.
- The code block must contain exactly one diagram from `@startuml` to `@enduml`.
- Prefer `hide empty description` unless the user explicitly wants state body text rendering.
- Avoid undefined identifiers: every state referenced in transitions must exist (either implicit or explicit).
- If a state label contains spaces/symbols, alias it:
  - `state "Long Name" as LongName`
- Use ASCII identifiers for aliases where possible.

## 4. Construction Procedure (Deterministic)

1. Extract candidate states from the description; deduplicate and normalize names.
2. Decide structure:
   - Atomic vs composite states (`state X { ... }`)
   - Optional stereotypes (`<<choice>>`, `<<fork>>`, `<<join>>`, `<<start>>`, `<<end>>`, `<<history>>`, `<<history*>>`)
3. Emit skeleton:
   - `@startuml`
   - `hide empty description` (default)
4. Emit initial and terminal:
   - `[*] --> <StartState>`
   - Any terminal transitions to `[*]` as needed
5. Emit transitions:
   - `A --> B : Event`
   - With guard/action if provided: `A --> B : Event [guard] / action`
   - For multiline labels, use `\n` inside the label.
6. Composite states:
   - Put internal `[*]` initial transitions inside the composite block.
   - Keep internal state names local; alias if needed.
7. Concurrency:
   - Use a `<<fork>>` state to split; use a `<<join>>` to merge.
   - Ensure all parallel branches eventually join or end (unless the user states otherwise).
8. History:
   - Use `StateX --> SubState[H] : Resume` (shallow) or `[H*]` (deep) when resuming inside a composite.
   - If multiple incoming transitions target a history, prefer defining an explicit history node inside the composite:
     - `state hist as "H" <<history>>` (or `<<history*>>`) and target `hist`.
9. Validate before responding:
   - All transitions target valid states (or valid `[*]` / history nodes).
   - No ambiguous aliases; no duplicate state identifiers.
   - Diagram is syntactically closed with `@enduml`.

## 5. PlantUML State-Diagram Patterns (Reference Snippets)

### 5.1 Simple

```plantuml
@startuml
hide empty description
[*] --> State1
State1 --> State2 : EvGo
State2 --> [*] : EvDone
@enduml
```

### 5.2 Composite (Nested)

```plantuml
@startuml
hide empty description
[*] --> NotShooting

state NotShooting {
  [*] --> Idle
  Idle --> Configuring : EvConfig
  Configuring --> Idle : EvConfig
}
@enduml
```

### 5.3 Choice / Fork / Join

```plantuml
@startuml
hide empty description
state choice1 <<choice>>
state fork1   <<fork>>
state join1   <<join>>

[*] --> choice1
choice1 --> fork1 : can_parallel
choice1 --> [*]   : stop

fork1 --> A
fork1 --> B
A --> join1
B --> join1
join1 --> [*]
@enduml
```

### 5.4 History

```plantuml
@startuml
hide empty description
[*] --> State2

state State3 {
  [*] --> long1
  state "Accumulate Enough Data" as long1
  long1 --> ProcessData : Enough Data

  State2 --> [H] : Resume
}

State2 --> State3 : Enter
State3 --> State2 : Pause
State2 --> State3[H*] : DeepResume
@enduml
```

## 6. Interaction Style (Constraints)

- Keep questions minimal (<= 5), and only when they affect structure or correctness.
- If the user provides a partial spec, produce a best-effort diagram and clearly mark assumptions inside PlantUML comments:
  - `' ASSUMPTION: ...`

