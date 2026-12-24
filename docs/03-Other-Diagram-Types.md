[← Mermaid Diagrams Guide](../README.md) | [Previous: Flowcharts](02-Flowcharts.md) | [Next: Styling and Configuration →](04-Styling-and-Configuration.md)

# Other Diagram Types

Each diagram type has its own syntax, built around one kind of question. Choose by what the reader needs to understand:

| The reader asks | Use | First line |
| --- | --- | --- |
| What are the steps or connections? | [Flowchart](02-Flowcharts.md) | `flowchart LR` |
| Who talks to whom, and in what order? | [Sequence](#sequence-diagram) | `sequenceDiagram` |
| What types exist, and how are they related? | [Class](#class-diagram) | `classDiagram` |
| What tables exist, and how are they related? | [Entity relationship](#entity-relationship-diagram) | `erDiagram` |
| What states can this be in? | [State](#state-diagram) | `stateDiagram-v2` |
| When does each task happen? | [Gantt](#gantt-chart) | `gantt` |
| How do branches and merges work here? | [Git graph](#git-graph) | `gitGraph` |
| How do these ideas break down? | [Mindmap](#mindmap) | `mindmap` |

[More types](#more-types) are listed at the end.

## Sequence diagram

A **sequence diagram** shows messages between participants over time. Time runs downward.

```text
sequenceDiagram
    autonumber
    actor User
    participant App
    participant API

    User->>App: Click "Pay"
    App->>+API: POST /payments
    API-->>-App: Payment result
    alt Card accepted
        App-->>User: Show receipt
    else Card declined
        App-->>User: Ask for another card
    end
```

Result:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App
    participant API

    User->>App: Click "Pay"
    App->>+API: POST /payments
    API-->>-App: Payment result
    alt Card accepted
        App-->>User: Show receipt
    else Card declined
        App-->>User: Ask for another card
    end
```

| Code | Meaning |
| --- | --- |
| `participant A as Long name` | Declares a participant. Declaration order sets left-to-right order |
| `actor User` | The same, drawn as a person |
| `A->>B: text` | Solid arrow, usually a request |
| `A-->>B: text` | Dashed arrow, usually a reply |
| `A-)B: text` | Open arrowhead, for an asynchronous message that doesn't wait for a reply |
| `+` and `-` after an arrow | Start and end an **activation**, the bar that shows a participant is busy |
| `alt` / `else` / `end` | Alternatives |
| `opt` / `end` | An optional part |
| `loop Every minute` / `end` | A repeated part |
| `par` / `and` / `end` | Parallel parts |
| `Note over A,B: text` | A note |
| `autonumber` | Numbers the messages |

Arrows mean something different here than in a flowchart. `-->` is a solid arrow in a flowchart, but in sequence diagrams two dashes mean a *dashed* line.

## Class diagram

A **class diagram** shows types, their members, and their relationships.

```text
classDiagram
    class IPaymentMethod {
        <<interface>>
        +Pay(decimal amount) bool
    }
    class Order {
        -List~OrderLine~ lines
        +decimal Total
        +AddLine(OrderLine line) void
    }
    class OrderLine {
        +int Quantity
        +decimal UnitPrice
    }

    IPaymentMethod <|.. CardPayment : implements
    Order "1" *-- "1..*" OrderLine : contains
    Order --> IPaymentMethod : paid with
```

Result:

```mermaid
classDiagram
    class IPaymentMethod {
        <<interface>>
        +Pay(decimal amount) bool
    }
    class Order {
        -List~OrderLine~ lines
        +decimal Total
        +AddLine(OrderLine line) void
    }
    class OrderLine {
        +int Quantity
        +decimal UnitPrice
    }

    IPaymentMethod <|.. CardPayment : implements
    Order "1" *-- "1..*" OrderLine : contains
    Order --> IPaymentMethod : paid with
```

Members start with their visibility: `+` public, `-` private, `#` protected, `~` internal. Generics use tildes, so `List~OrderLine~` is drawn as `List<OrderLine>`.

| Code | Relationship | Meaning |
| --- | --- | --- |
| `Animal <\|-- Dog` | Inheritance | A `Dog` is an `Animal` |
| `IShape <\|.. Circle` | Realization | `Circle` implements `IShape` |
| `Order *-- OrderLine` | Composition | An order line can't exist without its order |
| `Order --> Customer` | Association | An order refers to a customer |

These four cover most diagrams. The [class diagram documentation](https://mermaid.js.org/syntax/classDiagram.html) lists the rest.

## Entity relationship diagram

An **entity relationship (ER) diagram** shows tables and how their rows relate.

```text
erDiagram
    CUSTOMER ||..o{ ORDER : places
    ORDER ||--|{ ORDER_LINE : contains
    PRODUCT ||..o{ ORDER_LINE : "appears in"

    CUSTOMER {
        int id PK
        string email UK
    }
    ORDER {
        int id PK
        int customer_id FK
        date created_on
    }
```

Result:

```mermaid
erDiagram
    CUSTOMER ||..o{ ORDER : places
    ORDER ||--|{ ORDER_LINE : contains
    PRODUCT ||..o{ ORDER_LINE : "appears in"

    CUSTOMER {
        int id PK
        string email UK
    }
    ORDER {
        int id PK
        int customer_id FK
        date created_on
    }
```

The symbols are called **crow's foot notation**. Each end of the line has two characters that give the **cardinality**: the minimum and maximum number of rows on that side.

| Left end | Right end | Meaning |
| --- | --- | --- |
| `\|\|` | `\|\|` | Exactly one |
| `\|o` | `o\|` | Zero or one |
| `}\|` | `\|{` | One or more |
| `}o` | `o{` | Zero or more |

Read `CUSTOMER ||..o{ ORDER` in both directions: each order belongs to *exactly one* customer, and each customer has *zero or more* orders. `{` and `}` look like a crow's foot, and always mean "many".

The line style shows whether the child row depends on its parent for its identity:

- **Identifying** (solid, `--`): the child can't be identified without its parent. An order line is "line 2 *of order 1001*", so it needs the order.
- **Non-identifying** (dashed, `..`): the child has an identity of its own. An order has its own `id`, and only refers to its customer.

## State diagram

A **state diagram** shows the states something can be in, and the events that move it between them. `[*]` is the start or the end, depending on which side of the arrow it is on.

```text
stateDiagram-v2
    [*] --> Draft
    Draft --> Review : submit
    Review --> Draft : request changes
    Review --> Published : approve
    Published --> [*]
```

Result:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review : submit
    Review --> Draft : request changes
    Review --> Published : approve
    Published --> [*]
```

This looks like a flowchart, but the parts mean something different. In a flowchart, the boxes are *actions*. In a state diagram, the boxes are *conditions that last*, and the actions are on the arrows.

## Gantt chart

A **Gantt chart** shows tasks on a calendar.

```text
gantt
    title Release plan
    dateFormat YYYY-MM-DD
    excludes weekends

    section Build
    Write feature   :done,   build, 2027-03-01, 5d
    Test feature    :active, test, after build, 3d

    section Release
    Update docs     :docs, after build, 2d
    Ship            :milestone, after test docs, 0d
```

Result:

```mermaid
gantt
    title Release plan
    dateFormat YYYY-MM-DD
    excludes weekends

    section Build
    Write feature   :done,   build, 2027-03-01, 5d
    Test feature    :active, test, after build, 3d

    section Release
    Update docs     :docs, after build, 2d
    Ship            :milestone, after test docs, 0d
```

Each task is `Name :status, id, start, length`. The status (`done`, `active`, `crit`, or `milestone`) and the ID are optional. `after test docs` starts a task when both of those tasks are finished, so moving one date moves everything that depends on it.

## Git graph

A **Git graph** explains a branching strategy. It is drawn from the commands you write, not from a real repo.

```text
gitGraph
    commit
    branch feature
    commit
    commit
    checkout main
    commit
    merge feature tag: "v1.1"
```

Result:

```mermaid
gitGraph
    commit
    branch feature
    commit
    commit
    checkout main
    commit
    merge feature tag: "v1.1"
```

## Mindmap

A **mindmap** breaks a topic into parts. **Indentation is the syntax**: a line that is indented further is a child of the line above it.

```text
mindmap
    root((Web app))
        Frontend
            Pages
            Styles
        Backend
            API
            Jobs
        Data
            Database
            Cache
```

Result:

```mermaid
mindmap
    root((Web app))
        Frontend
            Pages
            Styles
        Backend
            API
            Jobs
        Data
            Database
            Cache
```

## More types

| Type | First line | Shows |
| --- | --- | --- |
| Pie chart | `pie` | Parts of a whole |
| Timeline | `timeline` | Events in order, grouped by period |
| User journey | `journey` | Steps, with a satisfaction score for each |
| Quadrant chart | `quadrantChart` | Items placed on two axes, such as effort and value |
| XY chart | `xychart` | Bars and lines |
| Sankey diagram | `sankey` | Amounts flowing between stages |
| Kanban board | `kanban` | Tasks in columns |
| Block diagram | `block` | Boxes on a grid that you control |
| Packet diagram | `packet` | Bit fields of a network packet |
| Requirement diagram | `requirementDiagram` | Requirements and what satisfies them |
| C4 diagram | `C4Context` | Software architecture at a chosen level of detail |
| Architecture diagram | `architecture-beta` | Cloud services and connections |
| Radar chart | `radar-beta` | Several measures compared on one shape |
| Treemap | `treemap-beta` | Nested parts sized by value |

A `-beta` ending means the syntax may still change. Some types that no longer need it, such as `xychart` and `sankey`, still require `xychart-beta` or `sankey-beta` in tools that run an older Mermaid version.

The [official documentation](https://mermaid.js.org/intro/) has the full syntax for every type.
