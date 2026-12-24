# Mermaid Diagrams Guide

Mermaid is a text language for drawing diagrams. You write a few lines describing what connects to what, and a renderer draws the picture.

**It works directly in Markdown files.** On GitHub, a code block labeled `mermaid` in any `.md` file is shown as a diagram. There is nothing to install, no image to export, and no link to maintain.

## Your first diagram

Put this in any Markdown file on GitHub:

````markdown
```mermaid
flowchart LR
    Browser --> Server
    Server --> Database
```
````

GitHub shows this:

```mermaid
flowchart LR
    Browser --> Server
    Server --> Database
```

Piece by piece:

| Text | Meaning |
| --- | --- |
| ` ```mermaid ` | The **info string** (the word after the opening backticks). It tells the Markdown host to draw this block instead of showing it as code |
| `flowchart` | The **diagram type**. It is always the first keyword, and it decides which syntax the rest of the block uses |
| `LR` | The direction: left to right |
| `Browser`, `Server`, `Database` | **Nodes**, the boxes. A node is created the first time you mention it |
| `-->` | An **edge**, a connection between two nodes, drawn with an arrowhead |

Notice what is missing: positions, sizes, and colors. You describe the structure, and Mermaid works out the **layout** (where everything goes).

## What problem it solves

Diagrams in documentation are usually exported images. Say a cache is added between the server and the database.

**Before, with an image:** find the original drawing file, or redraw it if nobody has it. Open the drawing tool, move the boxes apart, add one, export a PNG, and commit it. The reviewer sees that a binary file changed, but not what changed in it.

**After, with Mermaid:** edit the text. The reviewer sees exactly what changed:

```diff
 flowchart LR
     Browser --> Server
-    Server --> Database
+    Server --> Cache
+    Cache --> Database
```

This approach is called **diagrams as code**: the diagram's source is plain text that is versioned, reviewed, and merged with everything else in the repo.

## Why it was created

Knut Sveidqvist started Mermaid in 2014, after losing access to a diagram's original Visio file. He wanted diagrams to be as easy to write and maintain as Markdown. It is open source under the MIT license, and GitHub added built-in support in 2022.

## Pages

Start with the first two pages. That is enough for most README diagrams. Read the rest when you need it.

| Page | What it covers |
| --- | --- |
| **Start here** | |
| [1. Using Mermaid in Markdown](docs/01-Using-Mermaid-in-Markdown.md) | Adding diagrams to `.md` files, where Mermaid renders and where it doesn't, exporting images |
| [2. Flowcharts](docs/02-Flowcharts.md) | The most common diagram type: nodes, shapes, arrows, and groups |
| **As needed** | |
| [3. Other Diagram Types](docs/03-Other-Diagram-Types.md) | Sequence, class, state, ER, Gantt, Git, and more, with a guide to choosing one |
| [4. Styling and Configuration](docs/04-Styling-and-Configuration.md) | Colors, themes, layout options, and accessibility |
| [5. How Mermaid Works](docs/05-How-Mermaid-Works.md) | What happens between your text and the picture |
| [6. Pros, Cons, and Alternatives](docs/06-Pros-Cons-and-Alternatives.md) | When Mermaid fits, when it doesn't, and what to use instead |
| [7. Troubleshooting](docs/07-Troubleshooting.md) | Common errors, their causes, and fixes |

## More information

- [Official Mermaid documentation](https://mermaid.js.org/)
- [Mermaid Live Editor](https://mermaid.live), for trying diagrams in the browser
- [GitHub's guide to creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
