[← Mermaid Diagrams Guide](../README.md) | [Previous: Pros, Cons, and Alternatives](06-Pros-Cons-and-Alternatives.md)

# Troubleshooting

## Find the problem

1. **Read the line number in the error.** The mistake is usually on that line or the one before it.
2. **Paste the diagram into the [Live Editor](https://mermaid.live).** If it works there but not on GitHub, the cause is probably a [version difference](#it-works-in-the-live-editor-but-not-on-github).
3. **Cut it in half.** Remove about half of the diagram. If the error goes away, the problem was in the part you removed. Repeat until you find the line. Remove blocks such as `subgraph … end` or `alt … end` whole, because leaving half of one causes a new error.

## The code shows instead of a diagram

| Cause | Fix |
| --- | --- |
| The label is missing or misspelled | Use exactly ` ```mermaid ` |
| The host doesn't support Mermaid | Check [where it renders](01-Using-Mermaid-in-Markdown.md#where-else-it-renders), or export an image |
| The block is inside HTML such as `<details>` | Leave a blank line before the opening backticks |
| JavaScript is turned off | Turn it on, because Mermaid runs in the browser |

## "No diagram type detected"

Mermaid didn't recognize the first keyword. Check for:

- **A typo or wrong capitals.** It is `flowchart`, not `Flowchart`, and `sequenceDiagram`, not `sequencediagram`.
- **A missing type.** The diagram starts with `A --> B` and has no `flowchart LR` line.
- **A type that is too new** for the host's version.

## Parse errors

| Problem | Fails | Works | Why |
| --- | --- | --- | --- |
| Brackets in a label | `A[Call save()]` | `A["Call save()"]` | Brackets are shape syntax. Quotes mark them as text |
| `end` as a node ID | `A --> end` | `A --> finish[end]` | `end` closes a subgraph, so it can't be an ID. It is fine as a label |
| Semicolon in a sequence message | `A->>B: save; close` | `A->>B: save#59; close` | `;` ends a statement. `#59;` is its **entity code**, which stands for the character |
| Comment after code | `A --> B %% note` | Put `%% note` on its own line | A comment needs its own line |

## It renders, but it's wrong

These are harder to notice, because there is no error.

| What you see | Cause | Fix |
| --- | --- | --- |
| An edge ends in a circle or cross, and a letter is missing from the node's name | `A---order` is read as the circle edge `---o` followed by `rder`. The same happens with `x` | Add a space: `A--- order` |
| The end of a sequence message is missing | `#` starts a comment, so `Fix #5 now` becomes `Fix` | Use its entity code: `Fix #35;5 now` |
| A node appears twice | Different IDs, such as `api` and `API`. IDs are case-sensitive | Use the same ID each time |
| A subgraph ignores its `direction` | A node inside it links to something outside, which makes some versions use the outer direction | Link to the subgraph itself |
| Mindmap items are under the wrong parent | Indentation sets the structure | Use the same number of spaces for each level |
| Text is unreadable in dark mode | `fill` is set without `color` | [Set both](04-Styling-and-Configuration.md#color-nodes-with-classes) |

## It works in the Live Editor but not on GitHub

The Live Editor usually has a newer Mermaid version. [Check GitHub's version](01-Using-Mermaid-in-Markdown.md#where-it-works-on-github) with an `info` block, then compare it with the version noted beside the feature in the Mermaid documentation. If GitHub's is older, use an older syntax for the same thing, or export an image.

These depend on how the host set up Mermaid, so test them before relying on them:

- Icons, such as `fa:fa-car`
- Math in labels
- The `handDrawn` look
- Clickable nodes
- `layout: elk`

## The diagram is too big

Mermaid limits how much it will process, so that one diagram can't freeze the page. The error mentions the maximum text size or the edge limit. The host sets these limits, and a diagram can't raise them.

Splitting the diagram is the real fix. One that reaches these limits is already too large to read.
