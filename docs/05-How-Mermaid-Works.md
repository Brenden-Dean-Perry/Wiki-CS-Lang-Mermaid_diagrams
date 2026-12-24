[← Mermaid Diagrams Guide](../README.md) | [Previous: Styling and Configuration](04-Styling-and-Configuration.md) | [Next: Pros, Cons, and Alternatives →](06-Pros-Cons-and-Alternatives.md)

# How Mermaid Works

Mermaid is a JavaScript library that turns text into **SVG** (Scalable Vector Graphics), an image format made of shapes described in text. Because SVG stores shapes and not pixels, diagrams stay sharp at any zoom level.

It works much like a compiler: it reads source text, builds a structured model of it, and generates output from the model.

```mermaid
flowchart TD
    text["Your text"] --> detect["1. Detect the diagram type"]
    detect --> parse["2. Parse into a model"]
    parse --> layout["3. Calculate the layout"]
    layout --> draw["4. Draw the SVG"]
    parse -.->|invalid syntax| error["Error message"]
```

To see each step, follow this diagram through:

```text
flowchart LR
    order[Order] --> pay[Take payment]
    order --> stock{In stock?}
    stock -->|Yes| pick[Pick items]
    pay --> receipt[Send receipt]
    pick -->|Item missing| order
```

It is drawn like this:

```mermaid
flowchart LR
    order[Order] --> pay[Take payment]
    order --> stock{In stock?}
    stock -->|Yes| pick[Pick items]
    pay --> receipt[Send receipt]
    pick -->|Item missing| order
```

## Step 1: Detect the type

Mermaid skips any front matter and comments, then looks at the first keyword. `flowchart` selects the flowchart code.

This is why the first line matters so much. Each diagram type has its own parser and its own rules, and `-->` in a flowchart has nothing to do with `-->` in a sequence diagram. Keywords are also case-sensitive: `Flowchart LR` isn't recognized as any type.

## Step 2: Parse

The **parser** checks the text against the type's **grammar** (its formal syntax rules) and builds a model. For the example, the model holds roughly this:

| Node | Shape | Label |
| --- | --- | --- |
| `order` | Rectangle | Order |
| `pay` | Rectangle | Take payment |
| `stock` | Diamond | In stock? |
| `pick` | Rectangle | Pick items |
| `receipt` | Rectangle | Send receipt |

| Edge | Label |
| --- | --- |
| `order` → `pay` | |
| `order` → `stock` | |
| `stock` → `pick` | Yes |
| `pay` → `receipt` | |
| `pick` → `order` | Item missing |

There are no positions yet, only structure.

Parsing is all or nothing. If one line breaks the grammar, there is no complete model to draw, so one missing bracket replaces the *entire* diagram with an error.

## Step 3: Layout

Now Mermaid decides where things go. Some types have a simple rule. A sequence diagram puts participants in columns and messages in rows, and a Gantt chart uses dates.

Flowcharts and similar types are harder, because any node can connect to any other. They use **layered graph drawing**, also called the **Sugiyama method**:

1. **Break cycles.** A **cycle** is a path that leads back to where it started. Here, `order` → `stock` → `pick` → `order` is one, so nothing is clearly "first". The engine treats one edge, such as `pick` → `order`, as if it pointed the other way. It is still drawn in its real direction.
2. **Assign layers.** Each node goes in a layer after the nodes that point to it. With `LR` layers are columns, and with `TD` they are rows.

   | Layer 1 | Layer 2 | Layer 3 |
   | --- | --- | --- |
   | `order` | `pay`, `stock` | `pick`, `receipt` |

3. **Order each layer.** Rearrange the nodes within a layer so that fewer edges cross. With `pay` above `stock`, placing `pick` above `receipt` makes the edges `pay` → `receipt` and `stock` → `pick` cross. Swapping `pick` and `receipt` removes the crossing.
4. **Set coordinates.** Choose exact positions, and route the edges between them.

It is a little like arranging a group photo: first decide who stands in which row, then shuffle people within each row. The comparison stops there, because people in a photo aren't tied together. In a graph the edges are the hard part: moving one node to fix a crossing can create another one somewhere else.

Finding the ordering with the fewest crossings is **NP-hard**: no known method finds the best answer quickly for every graph. Layout engines use **heuristics** instead, which are shortcuts that give good results but not always the best one. This explains some behavior that can seem arbitrary:

- **There is no "put this box here" setting.** Position is a result, not an input.
- **A small edit can move everything.** One new edge can change a node's layer, and every later decision with it.
- **The order of your lines can change the picture**, because the heuristics often start from the order in which nodes appear.

The work is done by a **layout engine**. The default one has changed between major versions: Dagre in Mermaid 11, ELK in 12, and a new built-in engine in 13. The same text can therefore be arranged differently on two sites. Both pictures are correct, because the text only defines the connections.

## Step 4: Draw

Finally, Mermaid creates an SVG shape for each item in the model. In simplified form, the `order` node becomes:

```html
<g class="node" transform="translate(48, 60)">
  <rect width="80" height="54"></rect>
  <text>Order</text>
</g>
```

Themes and `classDef` styles are added as CSS.

## What GitHub does

Mermaid normally runs **in the reader's browser**, not on the server. GitHub works in two stages:

1. **On the server**, GitHub converts the Markdown to HTML and marks each `mermaid` block. The source text stays in the page.
2. **In the browser**, GitHub loads an `<iframe>` (a page embedded in another page) from a separate service. Mermaid runs inside it and draws the diagram.

```mermaid
sequenceDiagram
    participant B as Browser
    participant G as GitHub
    participant F as Rendering service

    B->>G: Open README.md
    G-->>B: HTML with marked mermaid blocks
    B->>F: Load an iframe for each block
    F-->>B: Page containing Mermaid
    Note over B: Mermaid draws the SVG
```

This has visible effects:

- Diagrams can appear a moment after the text.
- Without JavaScript, readers see the source text.
- The version of Mermaid is GitHub's choice, not yours.

## Security

A diagram on GitHub can be written by anyone, so its text can't be trusted. A malicious label could try to include a script. Two protections apply:

- **Security level.** Mermaid's default level, `strict`, cleans HTML in labels and turns off click handlers that run JavaScript. A diagram can't change this from its own front matter. If it could, the protection would be pointless.
- **Isolation.** GitHub's `<iframe>` keeps the diagram's page separate from the GitHub page around it.

If you add Mermaid to a site that shows content from other people, keep `securityLevel` at `strict`.
