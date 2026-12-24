[← Mermaid Diagrams Guide](../README.md) | [Previous: How Mermaid Works](05-How-Mermaid-Works.md) | [Next: Troubleshooting →](07-Troubleshooting.md)

# Pros, Cons, and Alternatives

In short: **use Mermaid for small and medium diagrams that live in Markdown and change over time.** Use something else when you need exact control over the picture, or when a diagram is large.

## Pros

| Advantage | Why it matters |
| --- | --- |
| Works directly in Markdown | On GitHub and GitLab there is no build step and no image file |
| Changes can be reviewed | A pull request shows which line changed, and Git can merge edits |
| Easy to update | Adding a step means adding a line, not rearranging boxes |
| Quick to learn | `A --> B` is already a working flowchart |
| One tool for many diagram types | Flowcharts, sequence diagrams, ER diagrams, and more |
| Readable without rendering | The source often makes sense as plain text |
| Easy to generate | A script can print it, for example from a database schema |
| Free and open source | MIT license |

## Cons

| Disadvantage | Why it happens | What helps |
| --- | --- | --- |
| Little control over position | Layout is [calculated](05-How-Mermaid-Works.md#step-3-layout), not chosen | Change the direction or line order. Use another tool if position matters |
| Large diagrams become hard to read | More edges mean more crossings, and pages shrink wide diagrams | Split them into an overview and details |
| Looks different between tools | Each host chooses its own version, theme, and layout engine | Check it where people will read it |
| New features arrive late | Hosts upgrade on their own schedule | Stay with well-established types and syntax |
| One mistake hides the whole diagram | Parsing is all or nothing | Preview before committing |
| Syntax differs between types | Each type has its own parser | Keep a working example to copy |
| Not supported everywhere | It needs JavaScript and a host that knows Mermaid | [Export an image](01-Using-Mermaid-in-Markdown.md#export-an-image) |

## Alternatives

**Text-based tools** keep the main benefit, a source you can review. On GitHub, they all need a step that turns them into images, because Mermaid is the only one of these that GitHub draws for you.

| Tool | Stronger than Mermaid at | Weaker than Mermaid at |
| --- | --- | --- |
| [PlantUML](https://plantuml.com/) | Detailed **UML** (Unified Modeling Language, a standard notation for software design), and shared include files | More syntax to learn, and fewer Markdown hosts draw it |
| [Graphviz](https://graphviz.org/) | Large graphs, with several layout engines and fine control | Only draws graphs, with no built-in sequence or Gantt types |
| [D2](https://d2lang.com/) | Polished architecture diagrams, with nested containers and a choice of layout engines | Built into fewer platforms, with fewer diagram types |
| [Structurizr DSL](https://docs.structurizr.com/dsl) | Architecture described once as a model, then drawn as several consistent views | Only for software architecture, using the C4 model |

**Visual editors** let you place everything by hand:

| Tool | Stronger than Mermaid at | Weaker than Mermaid at |
| --- | --- | --- |
| [draw.io](https://www.drawio.com/) (diagrams.net) | Exact layout, and large icon sets such as cloud services | Changes are hard to review in a pull request |
| [Excalidraw](https://excalidraw.com/) | Fast, informal sketches, and drawing together live | Changes are hard to review, and you arrange everything yourself |

[Kroki](https://kroki.io/) is a different kind of tool. It is a service that turns many text formats, including all four above and Mermaid, into images through one API. It helps when a team uses several of them.

### The same diagram in four languages

The basic ideas carry over, so learning one makes the others easier.

**Mermaid**

```text
flowchart LR
    Browser -->|HTTPS| Server
```

**PlantUML**

```text
@startuml
left to right direction
rectangle Browser
rectangle Server
Browser --> Server : HTTPS
@enduml
```

**Graphviz (DOT)**

```text
digraph {
    rankdir=LR
    Browser -> Server [label="HTTPS"]
}
```

**D2**

```text
direction: right
Browser -> Server: HTTPS
```

## Which one to choose

```mermaid
flowchart TD
    start([New diagram]) --> exact{Need exact<br>positions?}
    exact -->|Yes| visual[draw.io or Excalidraw]
    exact -->|No| big{Very large<br>graph?}
    big -->|Yes| graphviz[Graphviz]
    big -->|No| uml{Need detailed<br>UML?}
    uml -->|Yes| plantuml[PlantUML]
    uml -->|No| mermaid[Mermaid]
```

If you choose another tool, commit its source file next to the exported image. This avoids the problem Mermaid was created to solve: a picture that nobody can edit.
