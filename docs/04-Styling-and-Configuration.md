[← Mermaid Diagrams Guide](../README.md) | [Previous: Other Diagram Types](03-Other-Diagram-Types.md) | [Next: How Mermaid Works →](05-How-Mermaid-Works.md)

# Styling and Configuration

The defaults are fine for most diagrams. Add styling when color carries meaning, such as marking what is new or what failed.

## Color nodes with classes

In a flowchart, `classDef` defines a named style, and `:::` applies it:

```text
flowchart LR
    build[Build]:::ok --> test[Test]:::failed --> deploy[Deploy]

    classDef ok fill:#d4edda,stroke:#28a745,color:#155724
    classDef failed fill:#f8d7da,stroke:#dc3545,color:#721c24
```

Result:

```mermaid
flowchart LR
    build[Build]:::ok --> test[Test]:::failed --> deploy[Deploy]

    classDef ok fill:#d4edda,stroke:#28a745,color:#155724
    classDef failed fill:#f8d7da,stroke:#dc3545,color:#721c24
```

The properties are CSS for SVG: `fill` is the background, `stroke` is the border, and `color` is the text.

**Set `color` whenever you set `fill`.** Readers may use light or dark mode. If you set only a pale background, the text can stay light in dark mode and become unreadable.

| Code | What it styles |
| --- | --- |
| `class build,test ok` | Several nodes at once |
| `classDef default fill:#eee,color:#111` | Every node without its own class |
| `style build fill:#d4edda,color:#155724` | One node, without a class |
| `linkStyle 0 stroke:#dc3545` | One edge, by position. The first edge in the code is 0 |

Be careful with `linkStyle`: adding an edge earlier in the diagram changes the numbers, and the style moves to a different edge.

## Configure one diagram

Settings go in **front matter**, a block between `---` lines at the very top of the diagram. It is written in **YAML**, a text format for settings made of `name: value` lines:

```text
---
config:
  theme: neutral
---
flowchart LR
    cart[Cart] --> pay[Payment] --> ship[Shipping]
    pay --> receipt[Receipt]
```

Result:

```mermaid
---
config:
  theme: neutral
---
flowchart LR
    cart[Cart] --> pay[Payment] --> ship[Shipping]
    pay --> receipt[Receipt]
```

In YAML, indentation shows what belongs to what: `theme` must be indented under `config`.

Older examples use a **directive** instead, such as `%%{init: {"theme": "neutral"}}%%`. It still works, but it is deprecated in favor of front matter.

The setting you will use most is `theme`, which picks the color set: `default`, `neutral`, `dark`, `forest`, or `base`. `neutral` prints well in black and white.

Two more settings are **less dependable**, because they need features that the host may not include:

| Setting | Values | Effect | When it has no effect |
| --- | --- | --- | --- |
| `look` | `classic`, `handDrawn`, `neo` | The drawing style. `handDrawn` suggests a rough draft | Mermaid 13, unless the host added the plugin for it |
| `layout` | `dagre`, `elk` | The layout engine, explained in [How Mermaid Works](05-How-Mermaid-Works.md#step-3-layout) | `elk` in Mermaid 11, and both values in Mermaid 13, unless the host added them |

An unavailable value gives **no error**. The diagram is drawn as if the setting weren't there, so check the result on the host where people will read it.

**On GitHub, consider leaving `theme` out.** A theme you set applies to every reader, so a light theme stays light on a dark page. This is worst for a diagram title, which front matter can add with a `title: Order flow` line above `config`. The title has no box behind it, so a light theme draws dark text straight onto the dark page. A Markdown heading above the diagram is safer.

Some settings, such as the security level, can't be changed from inside a diagram at all. [Security](05-How-Mermaid-Works.md#security) explains why.

## Use your own colors everywhere

To recolor a whole diagram, use the `base` theme and set its **theme variables**. `base` is a neutral theme designed as a starting point for your own colors:

```text
---
config:
  theme: base
  themeVariables:
    primaryColor: "#e0f2f1"
    primaryTextColor: "#004d40"
    primaryBorderColor: "#00796b"
    lineColor: "#00796b"
---
flowchart LR
    idea[Idea] --> draft[Draft] --> done[Done]
```

Result:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#e0f2f1"
    primaryTextColor: "#004d40"
    primaryBorderColor: "#00796b"
    lineColor: "#00796b"
---
flowchart LR
    idea[Idea] --> draft[Draft] --> done[Done]
```

Write colors as hex codes in quotes. Without quotes, YAML reads `#` after a space as the start of a comment, so the value would be empty. Names such as `teal` also work, but hex codes are recommended, because Mermaid calculates matching border and text colors from these values.

## Make diagrams accessible

A screen reader can't describe a layout by looking at it. Add a title and a description, which are put in the output but not drawn:

```text
flowchart LR
    accTitle: Order flow
    accDescr: An order goes from cart to payment to shipping.
    cart[Cart] --> pay[Payment] --> ship[Shipping]
```

Also:

- **Don't use color alone to carry meaning.** Add words, such as `Test (failed)`.
- **State the main point in the text around the diagram.** This also helps anyone reading where the diagram doesn't render.
