---
name: plantuml-class-diagram
description: Convert a software codebase (repo/project) into ONE complete PlantUML class diagram (single @startuml..@enduml). Extract key types (class/interface/enum/etc) and important relationships (extends/implements/composition/aggregation/association/dependency). Apply PlantUML class-diagram syntax + readability/layout techniques from the official class-diagram guide.
---

# PlantUML Class Diagram Skill (Codebase ➜ PlantUML Class Diagram)

> Official syntax reference (primary): https://plantuml.com/zh/class-diagram

## 0. Definitions

- **Task**: Given a codebase (or a defined subset), output a **PlantUML class diagram** as text.
- **Complete diagram**: Exactly one diagram with `@startuml` ... `@enduml`, ready to render.
- **Type**: Any declared element such as `class`, `interface`, `enum`, `annotation`, `abstract class`, `entity`, `exception`, `protocol`, `struct`, etc. (Ref: “元素声明”)  
- **Relationship inference** (from code):
  - Inheritance: `extends` / subclassing
  - Realization: implements interface
  - Composition/Aggregation: has-a via fields/properties
  - Association/Dependency: uses types in parameters/return types/imports, etc.

---

## 1. Scope (When To Use / Not Use)

### Use when
- The user asks to **draw/convert/generate** a **class diagram** from a repository/project/module.
- The user wants a structural overview (domain model / architecture / module boundaries / key dependencies).

### Do not use when
- The user wants other UML diagrams (sequence/state/activity/component/deployment, etc.).
- The user only wants a conceptual explanation, not PlantUML.

---

## 2. Inputs You Should Collect (Minimal)

Ask clarifying questions **only if missing info changes the diagram structure**. Otherwise choose conservative defaults.

### 2.1 Target scope (MOST IMPORTANT)
- Root path / repo / module(s) to include
- Exclusions (default exclude):
  - `test/`, `tests/`, `__tests__/`, `spec/`, `examples/`, `docs/`, generated code, vendored deps
- If repo is huge: ask for 1–3 core packages/modules to focus on

### 2.2 Detail level (default: OVERVIEW)
- **OVERVIEW**: types + relationships; hide most members
- **API**: show public/protected members with simplified signatures
- **DETAILED**: show key fields + key methods (still no bodies)

### 2.3 Relationship inference strength (default: MEDIUM)
- **STRICT**: only explicit inheritance/implements + field types
- **MEDIUM**: + parameter/return types create dependencies
- **AGGRESSIVE**: + pattern heuristics (DI/service/repository) if user requests

### 2.4 Presentation preferences (optional)
- Layout direction (default on for medium/large): `left to right direction`
- Grouping: by package/namespace based on folder/module structure
- Hide unlinked types in overview (default on): `hide @unlinked` (Ref: “隐藏或删除未关联的类”)

---

## 3. Output Contract (Must Follow)

- Output exactly **one** fenced code block with language tag `plantuml`.
- That code block contains exactly one diagram:
  - starts with `@startuml`
  - ends with `@enduml`
- If assumptions are made, annotate inside PlantUML comments:
  - `' ASSUMPTION: ...`
- Avoid undefined identifiers:
  - every referenced type in relations should be declared (explicitly or implicitly)
- If type display names contain spaces/symbols, alias them with `as` and always reference the alias (Ref: “在元素名称和关系标签中使用非字母”).

---

## 4. Deterministic Construction Procedure (Codebase ➜ Diagram)

### 4.1 Build an internal “type index”
1. Identify language(s) and source roots.
2. Enumerate files in scope (apply excludes).
3. Extract type declarations:
   - name, kind (class/interface/enum/annotation/abstract/etc.)
   - namespace/package/module path
   - base class (if any)
   - implemented interfaces (if any)
   - key members (depending on detail level)
4. Normalize names:
   - Prefer fully qualified names internally (namespace + name)
   - Use aliases for rendering if needed

### 4.2 Decide what to include (control diagram size)
- If total types ≤ ~80: include all in scope.
- If bigger:
  - Prefer OVERVIEW + `hide @unlinked`
  - Include only “important types”:
    - entrypoint-adjacent, high-fan-in, exported/public, core domain models
  - Optionally output with `page NxM` split (Ref: “拆分大文件”)

### 4.3 Infer relationships (generate edges)
**Order matters**: (1) inheritance/implements, (2) composition/aggregation/association, (3) dependencies.

1. **Inheritance**:
   - subclass extends base: `Base <|-- Sub`
   - or `class Sub extends Base` (Ref: “继承(Extends) 和 实现(implements)”)
2. **Implements**:
   - `Interface <|.. Impl` or `class Impl implements Interface`
3. **Composition/Aggregation** from fields:
   - If field is owned strongly (lifecycle tied): `Owner *-- Part` (Ref: “构成 *--”)
   - If field is shared/optional/ref: `Owner o-- Part` (Ref: “聚合 o--”)
4. **Associations**:
   - general link: `A -- B`
   - use label + multiplicity if confident (Ref: “关系上的标签”)
5. **Dependencies**:
   - strong: `A --> B` (Ref: “依赖性 -->”)
   - weak: `A ..> B` (Ref: “依赖 ..>”)

### 4.4 Infer multiplicities (best-effort)
- Collection/array/map-like field implies many:
  - `Owner "1" *-- "0..*" Item`
- Optional/nullable implies `0..1`
- If unsure, omit multiplicity (prefer correctness over guessing)

### 4.5 Emit PlantUML with readability defaults
Default recommended directives (tweak based on user request):
- `hide empty members` (Ref: “隐藏属性、函数等” / `hide empty members`)
- OVERVIEW: `hide @unlinked` (Ref: “隐藏或删除未关联的类”)
- Large diagram: `left to right direction`
- Optional (if user dislikes icon visibility): `skinparam classAttributeIconSize 0` (Ref: “定义能见度”)

### 4.6 Validate before responding
- Every referenced identifier exists (or is intentionally implicit)
- No alias collisions
- Diagram renders as one `@startuml..@enduml` block

---

## 5. Practical Defaults for Codebase Conversion

### 5.1 Naming & grouping
- Prefer grouping by package/namespace:
  - `package "foo.bar" { ... }` or `namespace foo.bar { ... }`
- If same short name exists in multiple packages, must use `namespace` (Ref: “命名空间（Namespaces）”)

### 5.2 Member rendering rules
- OVERVIEW:
  - don’t list members; rely on relationships
- API:
  - show only public/protected fields/methods; hide private noise
- DETAILED:
  - show only “semantic” fields and main methods (avoid getters/setters unless meaningful)

### 5.3 Handling external deps
- Default: do not declare standard library/framework types
- If those types are important, either:
  - declare them as simple `class ExternalType` with stereotype `<<external>>`, or
  - omit and keep only dependencies

---

# 6. PlantUML Class Diagram Techniques Reference (AI-Friendly Cheat Sheet)

Each technique includes:
- **When**: when to use
- **Syntax**: minimal syntax pattern
- **Snippet**: a tiny reference you can copy/adapt
- **Ref**: official section

---

## 6.1 Element declarations (types)
**When**: declare types in the diagram  
**Syntax**: `class X`, `interface X`, `enum X`, `abstract class X`, `annotation X`, etc.  
**Ref**: “元素声明” https://plantuml.com/zh/class-diagram

~~~plantuml
@startuml
abstract class AbstractA
interface IService
enum Status { OPEN; CLOSED }
annotation Deprecated
class User
@enduml
~~~

Supported keywords list includes (as shown in docs): `abstract`, `abstract class`, `annotation`, `circle`/`()`, `class`, `diamond`/`<>`, `entity`, `enum`, `exception`, `interface`, `metaclass`, `protocol`, `stereotype`, `struct`. (Ref: “元素声明”)

---

## 6.2 Core relationships (solid vs dashed)
**When**: connect types  
**Syntax** (Ref: “类之间的关系”):
- Extend: `<|--`
- Implement: `<|..`
- Composition: `*--`
- Aggregation: `o--`
- Dependency (strong): `-->`
- Dependency (weak): `..>`
- Use `..` instead of `--` for dashed lines

~~~plantuml
@startuml
Base <|-- Sub
IService <|.. ServiceImpl
Order *-- LineItem
Team o-- Member
Controller --> Service
Controller ..> Logger
@enduml
~~~

---

## 6.3 Relationship labels + multiplicities + direction markers
**When**: show role/multiplicity/meaning on edges  
**Syntax** (Ref: “关系上的标签”):
- `A "1" *-- "many" B : label`
- Add `<` or `>` at label start/end to show direction of effect

~~~plantuml
@startuml
class Car
Engine - Car : drives >
Car *- Wheel : owns 4 >
Car -- Person : < owner
@enduml
~~~

---

## 6.4 Non-alphanumeric names + aliases + quoting
**When**: display name contains spaces, slashes, symbols  
**Syntax** (Ref: “在元素名称和关系标签中使用非字母”):
- `class "This is my class" as class1`
- `class class2 as "It works this way too"`
- After aliasing, always reference alias elsewhere.

~~~plantuml
@startuml
class "This is my class" as C1
class C2 as "It works this way too"
C2 *-- "foo/dummy" : use
@enduml
~~~

### Special note about names starting with `$`
**When**: you use `$Name` as an identifier  
**Rule** (Ref: same section): names starting with `$` may be treated as tags by `hide/remove`.  
**Fix**: give them an alias.

~~~plantuml
@startuml
class "$C2" as DollarC2
remove DollarC2
@enduml
~~~

---

## 6.5 Add members (fields/methods) quickly with `:`
**When**: quick member lines without full body  
**Syntax** (Ref: “添加方法”):
- `ClassName : memberOrMethod`

~~~plantuml
@startuml
Object <|-- ArrayList
Object : equals()
ArrayList : Object[] elementData
ArrayList : size()
@enduml
~~~

---

## 6.6 Full class body with `{ ... }` + `{field}` / `{method}`
**When**: structured members  
**Syntax** (Ref: “添加方法”):
- `class X { ... }`
- Use `{field}` or `{method}` to override automatic detection

~~~plantuml
@startuml
class Dummy {
  String data
  void methods()
  {field} A field (despite parentheses)
  {method} Some method
}
@enduml
~~~

---

## 6.7 Visibility markers + show real symbols (disable icons)
**When**: indicate member visibility or keep UML symbols  
**Syntax** (Ref: “定义能见度(可访问性)”):
- `-` private, `#` protected, `~` package private, `+` public
- `skinparam classAttributeIconSize 0` shows the symbols themselves

~~~plantuml
@startuml
skinparam classAttributeIconSize 0
class Dummy {
  -field1
  #field2
  ~method1()
  +method2()
}
@enduml
~~~

---

## 6.8 Abstract/static/classifier modifiers
**When**: mark static/abstract members  
**Syntax** (Ref: “抽象与静态”):
- `{static}` or `{classifier}`
- `{abstract}`
- can appear at line start or end

~~~plantuml
@startuml
class Dummy {
  {static} String id
  {abstract} void methods()
}
@enduml
~~~

---

## 6.9 Advanced class body separators + titled sections
**When**: control grouping/order of members  
**Syntax** (Ref: “高级类体”): separators `--` `..` `==` `__` and you can put titles inside them.

~~~plantuml
@startuml
class User {
  .. Simple Getter ..
  + getName()
  + getAddress()
  .. Some setter ..
  + setName()
  __ private data __
  int age
  -- encrypted --
  String password
}
@enduml
~~~

---

## 6.10 Stereotypes + notes (around classes)
**When**: annotate meaning (e.g., `<<service>>`) and attach notes  
**Syntax** (Ref: “备注和版型”):
- stereotype: `class Object << general >>`
- notes: `note top of X : ...`
- floating note: `note "..." as N1`
- connect note with dotted `..`

~~~plantuml
@startuml
class Object << general >>
Object <|--- ArrayList

note top of Object : In java, every class\nextends this one.

note "This is a floating note" as N1
note "This note is connected\nto several objects." as N2
Object .. N2
N2 .. ArrayList
@enduml
~~~

---

## 6.11 Rich notes (HTML-like tags) + multi-line notes
**When**: emphasize text, color, size, embed image  
**Syntax** (Ref: “备注中的更多功能”):
- `<b> <u> <i> <s>/<del>/<strike>`
- `<color:royalBlue>` / `<font color="...">`
- `<size:18>`
- `<img:filename>` (file must be accessible)

~~~plantuml
@startuml
class Foo
note top of Foo
  In java, <size:18>every</size> <u>class</u>
  <b>extends</b> <i>this</i> one.
end note
@enduml
~~~

---

## 6.12 Notes on members (fields/methods) + overload disambiguation
**When**: annotate a specific member  
**Syntax** (Ref: “注释属性 (field, attribute, member) 或方法”):
- `note left of A::counter ... end note`
- For overloaded methods, quote the signature: `A::"start(int timeoutms)"`
**Constraints** (from docs):
- only supports left/right (not top/bottom)
- cannot be used together with namespace separator `::` meaning (be careful)

~~~plantuml
@startuml
class A {
  {static} int counter
  +void {abstract} start(int timeoutms)
  +void {abstract} start(Duration timeout)
}
note left of A::counter
  member note
end note
note right of A::"start(int timeoutms)"
  int timeout version
end note
@enduml
~~~

---

## 6.13 Notes on links
**When**: annotate an edge  
**Syntax** (Ref: “链接的注释”):
- `note on link`
- `note left/right/bottom on link`

~~~plantuml
@startuml
class Dummy
Dummy --> Foo : A link
note on link #red: note that is red
Dummy --> Foo2 : Another link
note right on link #blue
this is my note on right link
end note
@enduml
~~~

---

## 6.14 Hide/show members, circles, stereotypes; hide/show specific classes
**When**: reduce clutter or focus on certain parts  
**Syntax** (Ref: “隐藏属性、函数等” + “隐藏类”):
- `hide empty members`
- `hide fields|methods|members`
- `hide circle`
- `hide stereotype` / `show stereotype`
- `show <ClassName> methods` etc.

~~~plantuml
@startuml
class Dummy1 { +myMethods() }
class Dummy2 { +hiddenMethod() }
class Dummy3 <<Serializable>> { String name }

hide members
hide <<Serializable>> circle
show Dummy1 methods
show <<Serializable>> fields
@enduml
~~~

---

## 6.15 Remove classes (stronger than hide)
**When**: after `!include` you want to delete some classes  
**Syntax** (Ref: “删除类”): `remove Foo2`

~~~plantuml
@startuml
class Foo1
class Foo2
Foo2 *-- Foo1
remove Foo2
@enduml
~~~

---

## 6.16 Tag elements with `$tag` + hide/remove/restore by tag or wildcard
**When**: selectively toggle groups  
**Syntax** (Ref: “隐藏、删除或还原标记元素或通配符”):
- `class C1 $tag13 $tag1`
- `hide $tag13` / `remove $tag13` / `restore $tag1`
- `remove *` then `restore $tag1`

~~~plantuml
@startuml
class C1 $tag13 $tag1
interface I1 $tag13
C1 -- I1

remove *
restore $tag1
@enduml
~~~

---

## 6.17 Hide/remove unlinked classes
**When**: OVERVIEW diagram; keep only connected components  
**Syntax** (Ref: “隐藏或删除未关联的类”):
- `hide @unlinked` or `remove @unlinked`

~~~plantuml
@startuml
class C1
class C2
class C3
C1 -- C2
hide @unlinked
@enduml
~~~

---

## 6.18 Generics + disable generic drawing
**When**: represent generic types  
**Syntax** (Ref: “泛型（generics）”):
- `class Foo<? extends Element>`
- disable generic drawing: `skinparam genericDisplay old`

~~~plantuml
@startuml
class Foo<? extends Element> {
  int size()
}
Foo *- Element
@enduml
~~~

---

## 6.19 “Spot” (custom circled marker on type)
**When**: custom emblem letter + color (often with stereotypes)  
**Syntax** (Ref: “指定标记（Spot）”):
- `class System << (S,#FF7700) Singleton >>`

~~~plantuml
@startuml
class System << (S,#FF7700) Singleton >>
class Date << (D,orchid) >>
@enduml
~~~

---

## 6.20 Packages + nested packages + background color
**When**: group by module/package, prevent clutter  
**Syntax** (Ref: “包”):
- `package "Name" #DDDDDD { ... }`

~~~plantuml
@startuml
package "Classic Collections" #DDDDDD {
  Object <|-- ArrayList
}
@enduml
~~~

---

## 6.21 Package styles (rectangle/node/folder/...)
**When**: change package visual style  
**Syntax** (Ref: “包样式”):
- `skinparam packageStyle rectangle`
- or package stereotype templates: `package foo <<Folder>> { ... }`

~~~plantuml
@startuml
skinparam packageStyle rectangle
package foo1.foo2 {}
package foo1.foo2.foo3 { class Object }
foo1.foo2 +-- foo1.foo2.foo3
@enduml
~~~

---

## 6.22 Namespaces + fully qualified references
**When**: same class name exists in different packages  
**Syntax** (Ref: “命名空间（Namespaces）”):
- `namespace net.dummy { ... }`
- refer to default namespace with leading dot: `.BaseClass`
- refer across namespaces with fully qualified name: `net.dummy.Person`

~~~plantuml
@startuml
class BaseClass
namespace net.dummy #DDDDDD {
  .BaseClass <|-- Person
}
namespace net.foo {
  net.dummy.Person <|- Person
}
@enduml
~~~

> Note from docs: namespaces and packages are now synonymous (still supported). (Ref: same section)

---

## 6.23 Auto namespace creation + custom separator
**When**: you want `::` or other separator instead of `.`  
**Syntax** (Ref: “自动创建命名空间”):
- `set namespaceSeparator ::`
- disable auto package creation: `set namespaceSeparator none`

~~~plantuml
@startuml
set namespaceSeparator ::
class X1::X2::foo { some info }
@enduml
~~~

---

## 6.24 Lollipop interface (棒棒糖接口)
**When**: draw lollipop interface style  
**Syntax** (Ref: “棒棒糖接口”):
- `bar ()- foo`
- `bar ()-- foo`
- `foo -() bar`

~~~plantuml
@startuml
class Foo
Bar ()- Foo
@enduml
~~~

---

## 6.25 Change arrow direction (layout hint)
**When**: nudge Graphviz direction  
**Syntax** (Ref: “改变箭头方向”):
- Use single dash `-` (or dot) for horizontal
- Reverse link direction
- Use `-left->`, `-right->`, `-up->`, `-down->` (abbrev allowed)
- Also supports `left to right direction`

~~~plantuml
@startuml
left to right direction
Foo -left-> LeftThing
Foo -right-> RightThing
@enduml
~~~

---

## 6.26 Association class (“关系”类 / association class)
**When**: relationship itself has attributes/methods (Enrollment between Student and Course)  
**Syntax** (Ref: ““关系”类”):
- After declaring relation: `(A, B) .. AssocClass`

~~~plantuml
@startuml
class Student { Name }
Student "0..*" - "1..*" Course
(Student, Course) .. Enrollment
class Enrollment { drop(); cancel() }
@enduml
~~~

---

## 6.27 Association on same class (incubation feature)
**When**: model “edge” as a node for same-class endpoints  
**Syntax** (Ref: “同级关联(Association on same classe)”):
- `<> Node`
- connect `A . Node` then `Node - "from ..." A`, `Node - "to ..." A`

~~~plantuml
@startuml
class Station { +name: String }
class Route { +cost: Time }
<> Node
Route . Node
Node - "from 0..*" Station
Node - "to 0..*" Station
@enduml
~~~

---

## 6.28 Skin parameters (global styling)
**When**: unify style, colors, fonts  
**Syntax** (Ref: “样式参数”):
- `skinparam class { BackgroundColor ... ArrowColor ... BorderColor ... }`
- `skinparam stereotypeCBackgroundColor ...`

~~~plantuml
@startuml
skinparam class {
  BackgroundColor PaleGreen
  ArrowColor SeaGreen
  BorderColor SpringGreen
}
class A
class B
A --> B
@enduml
~~~

---

## 6.29 Template styles for stereotyped classes
**When**: different look per stereotype  
**Syntax** (Ref: “模板样式”):
- `BackgroundColor<<Foo>> Wheat`
- `BorderColor<<Foo>> Tomato`

~~~plantuml
@startuml
skinparam class {
  BackgroundColor<<Foo>> Wheat
  BorderColor<<Foo>> Tomato
}
class C1 <<Foo>>
@enduml
~~~

---

## 6.30 Gradient colors
**When**: gradient backgrounds  
**Syntax** (Ref: “渐变颜色”):
- `#color1|color2` or `#color1/color2` etc (direction differs)

~~~plantuml
@startuml
class Demo #lightgreen|yellow
@enduml
~~~

---

## 6.31 Line styles on links using `[]` and mixed styles
**When**: bold/dashed/dotted/hidden/plain edges; thickness/color  
**Syntax** (Ref: “线样式” + “混合样式”):
- `A -[dashed]-> B`
- `A -[#red,dashed,thickness=2]-> B`

~~~plantuml
@startuml
class A
class B
A -[bold]-> B
A -[#red,dashed,thickness=2]-> B
A -[hidden]-> B
@enduml
~~~

---

## 6.32 Inline link style with `#line:...` / `#...;...`
**When**: style a single relation (color/line/text)  
**Syntax** (Ref: “改变类颜色和样式 (单行样式)” and link examples):
- `A --> B #line:red;line.bold;text:red : label`

~~~plantuml
@startuml
class A
class B
A --> B #line:red;line.bold;text:red : important
@enduml
~~~

---

## 6.33 Layout helpers: `together {}` + hidden links
**When**: Graphviz layout not ideal; keep a cluster together; force ordering  
**Syntax** (Ref: “辅助布局”):
- `together { class X ... }`
- `A -[hidden]-> B` for invisible constraints

~~~plantuml
@startuml
class Bar1
class Bar2
together {
  class Together1
  class Together2
  class Together3
}
Together1 - Together2
Together2 - Together3
Together2 -[hidden]--> Bar1
Bar1 -[hidden]-> Bar2
@enduml
~~~

---

## 6.34 Split big diagrams into multiple pages
**When**: very large diagrams; render as tiled images  
**Syntax** (Ref: “拆分大文件”):
- `page 2x2`
- `skinparam pageMargin ...`
- `skinparam pageExternalColor ...`
- `skinparam pageBorderColor ...`

~~~plantuml
@startuml
page 2x2
skinparam pageMargin 10
skinparam pageExternalColor gray
skinparam pageBorderColor black
class A
class B
A -- B
@enduml
~~~

---

## 6.35 Group inheritance arrow heads
**When**: many subclasses; reduce arrow clutter  
**Syntax** (Ref: “分组继承关系(Grouping inheritance arrow heads)”):
- `skinparam groupInheritance <threshold>`

~~~plantuml
@startuml
skinparam groupInheritance 2
A <|-- B
A <|-- C
A <|-- D
@enduml
~~~

---

## 6.36 Arrows from/to class members
**When**: show field-to-field mapping or FK-like relations  
**Syntax** (Ref: “类成员的箭头方向(Arrows from/to class members)”):
- `Foo::field1 --> Bar::field3 : label`
- also works with `left to right direction`

~~~plantuml
@startuml
class Foo {
  + field1
  + field2
}
class Bar {
  + field3
  + field4
}
Foo::field1 --> Bar::field3 : foo
@enduml
~~~

---

## 6.37 `extends` / `implements` keywords (alternative to arrows)
**When**: you prefer Java-like declarations  
**Syntax** (Ref: “继承(Extends) 和 实现(implements)”):
- `class ArrayList implements List`
- `class ArrayList extends AbstractList`

~~~plantuml
@startuml
class ArrayList implements List
class ArrayList extends AbstractList
@enduml
~~~

---

# 7. Recommended Output Template (Default for OVERVIEW)

Use this as the starting skeleton for codebase conversion:

~~~plantuml
@startuml
' Defaults for readability (tune per request)
hide empty members
hide @unlinked
left to right direction

' If you prefer UML symbols (+ - # ~) instead of icons:
' skinparam classAttributeIconSize 0

' === Packages / namespaces here ===
' package "my.module" { ... }

' === Types + relationships here ===

@enduml
~~~

---

## 8. Interaction Style Constraints (for this skill)

- Ask at most **3–5** questions, only if they change structure/correctness.
- If user provides partial scope, proceed with best-effort and mark assumptions:
  - `' ASSUMPTION: focusing on packages ...`
- Prefer correctness and readability over completeness in huge repos:
  - OVERVIEW + hide @unlinked + packages + core relationships first.