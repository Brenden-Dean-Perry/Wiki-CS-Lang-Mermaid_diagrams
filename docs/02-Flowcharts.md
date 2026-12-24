[← Mermaid Diagrams Guide](../README.md) | [Previous: Using Mermaid in Markdown](01-Using-Mermaid-in-Markdown.md) | [Next: Other Diagram Types →](03-Other-Diagram-Types.md)

# Flowcharts

A **flowchart** shows steps, decisions, or connected parts. It is the most flexible diagram type, and a good default when nothing more specific fits.

## Direction

The first line is `flowchart` followed by a direction:

| Code | Direction | Works well for |
| --- | --- | --- |
| `TD` or `TB` | Top to bottom | Decisions and processes |
| `LR` | Left to right | Pipelines and request paths |
| `BT` | Bottom to top | Layers that build upward |
| `RL` | Right to left | Rarely needed |

You will also see `graph` instead of `flowchart` in older examples. It means the same thing.

## Nodes: ID and label

A node has an **ID**, which you use to refer to it, and an optional **label**, which readers see. In `api[Orders API]`, the ID is `api` and the label is `Orders API`.

Define the label once, then use the short ID everywhere else:

```text
flowchart LR
    web[Web app] --> api[Orders API]
    mobile[Mobile app] --> api
    api --> db[(Orders database)]
```

Result:

```mermaid
flowchart LR
    web[Web app] --> api[Orders API]
    mobile[Mobile app] --> api
    api --> db[(Orders database)]
```

**Put a label in double quotes when it contains brackets, parentheses, or other punctuation.** Those characters are also Mermaid syntax, so without quotes the parser can't tell where the label ends:

| | Code |
| --- | --- |
| Fails | `A[Call save()]` |
| Works | `A["Call save()"]` |

Use `<br>` inside a quoted label for a line break: `A["First line<br>Second line"]`.

## Shapes

The brackets around the label choose the shape. By convention, some shapes have a meaning:

| Code | Shape | Usual meaning |
| --- | --- | --- |
| `A[Text]` | Rectangle | Step or component |
| `A(Text)` | Rounded rectangle | Step, softer look |
| `A([Text])` | Stadium (pill) | Start or end |
| `A{Text}` | Diamond | Decision |
| `A[(Text)]` | Cylinder | Database or storage |
| `A((Text))` | Circle | Connection point or event |
| `A[/Text/]` | Parallelogram | Input or output |
| `A[[Text]]` | Rectangle with double sides | Subprocess defined elsewhere |

```mermaid
flowchart LR
    a[Step] ~~~ c([Start or end]) ~~~ d{Decision} ~~~ e[(Database)]
    f((Event)) ~~~ g[/Input/] ~~~ h[[Subprocess]] ~~~ b(Rounded)
```

There is also a general form that names the shape, and it covers many more of them: `A@{ shape: cyl, label: "Orders" }`. See the [full shape list](https://mermaid.js.org/syntax/flowchart.html).

## Edges

| Code | Result |
| --- | --- |
| `A --> B` | Arrow |
| `A --- B` | Line without an arrowhead |
| `A -.-> B` | Dotted arrow, often used for optional or asynchronous steps |
| `A ==> B` | Thick arrow, often used for the main path |
| `A <--> B` | Arrow in both directions |
| `A -->\|text\| B` | Arrow with a label |
| `A --> B --> C` | A chain |
| `A & B --> C` | Both `A` and `B` connect to `C` |
| `A ---> B` | An extra dash asks for a longer edge |
| `A ~~~ B` | An invisible link, which only affects the layout |

```text
flowchart LR
    request[Request] --> valid{Valid?}
    valid -->|No| reject[Return 400]
    valid ==>|Yes| save[Save order]
    save -.->|later| email[Send email]
```

Result:

```mermaid
flowchart LR
    request[Request] --> valid{Valid?}
    valid -->|No| reject[Return 400]
    valid ==>|Yes| save[Save order]
    save -.->|later| email[Send email]
```

## Groups with subgraphs

A **subgraph** draws a labeled box around related nodes. It starts with `subgraph` and finishes with `end`:

```text
flowchart LR
    user([User]) --> web

    subgraph cloud [Cloud]
        web[Web server] --> api[API]
        subgraph data [Data layer]
            cache[(Cache)]
            db[(Database)]
        end
        api --> cache
        api --> db
    end
```

Result:

```mermaid
flowchart LR
    user([User]) --> web

    subgraph cloud [Cloud]
        web[Web server] --> api[API]
        subgraph data [Data layer]
            cache[(Cache)]
            db[(Database)]
        end
        api --> cache
        api --> db
    end
```

Two behaviors to know:

- **An edge can connect to a whole subgraph** by its ID, for example `monitor --> cloud`.
- **A subgraph can set its own direction** with a line such as `direction TB` inside it. Some Mermaid versions ignore that line when a node inside the subgraph is linked to something outside, because the connection ties the two layouts together. Linking to the subgraph itself avoids this.

## Comments

A line that starts with `%%` is a comment and isn't drawn:

```text
flowchart LR
    %% The cache was added to reduce database load.
    api --> cache
```

## Keep flowcharts readable

- **One idea per diagram.** If a diagram needs a paragraph to explain how to read it, split it.
- **Keep it small.** As a rule of thumb, consider splitting a diagram at around 15 nodes. This isn't a Mermaid limit, but diagrams get harder to follow as edges start crossing.
- **Label every edge that leaves a decision**, so nobody has to guess which way is "yes".
- **Use meaningful IDs.** `api --> db` can be understood in a diff, and `A --> B` can't.
- **If the layout looks tangled, change the direction or the order of the lines first.** Order often affects where nodes go, for reasons explained in [How Mermaid Works](05-How-Mermaid-Works.md#step-3-layout).
