[← Mermaid Diagrams Guide](../README.md) | [Next: Flowcharts →](02-Flowcharts.md)

# Using Mermaid in Markdown

Mermaid can be written directly in a Markdown file. You don't create a separate diagram file, and you don't need an image link.

## Add a diagram to a Markdown file

1. Open any `.md` file, such as `README.md`.
2. Add a **fenced code block** (a block between two lines of three backticks) with `mermaid` after the opening backticks.
3. Write the diagram inside it.
4. Commit the file. GitHub shows the diagram on the file's page.

````markdown
## How sign-in works

The app checks the session first, and only asks for a password when needed.

```mermaid
flowchart TD
    Start([Open app]) --> Check{Valid session?}
    Check -->|Yes| Home[Show home page]
    Check -->|No| Login[Show sign-in page]
```

See the API docs for details.
````

The block renders in place, with the text around it unchanged:

```mermaid
flowchart TD
    Start([Open app]) --> Check{Valid session?}
    Check -->|Yes| Home[Show home page]
    Check -->|No| Login[Show sign-in page]
```

Mermaid is **not part of Markdown itself**. To standard Markdown, this is an ordinary code block with a language label, like `csharp` or `json`. The host (GitHub, for example) has to recognize the label and draw the diagram. This has a useful side effect: where Mermaid isn't supported, readers see the source text, which is often still understandable.

### Details that matter

- **Show the code instead of the diagram** by using a different label, such as `text`. This wiki does that wherever it shows source next to its result.
- **Inside a list**, indent the whole block to line up with the item's text, or the list ends early.
- **Inside a collapsible `<details>` section**, leave a blank line after `</summary>`, or the block is treated as HTML instead of Markdown.
- **Keep each diagram small.** GitHub scales wide diagrams down to fit the page, so a large one becomes hard to read.
- **Expect controls in the bottom-right corner.** GitHub places zoom and move buttons over the diagram, and they can cover part of a wide one in a narrow window. The buttons at the top right open a larger view and copy the source.

## Where it works on GitHub

| Location | Renders? |
| --- | --- |
| Markdown files, including `README.md` | Yes |
| Issues and pull requests, including comments | Yes |
| Discussions | Yes |
| Wikis | Yes |

GitHub chooses the Mermaid version, and it can be behind the latest release. To see which version it is running, put this in a comment box and open the **Preview** tab:

````markdown
```mermaid
info
```
````

This matters when an example from the Mermaid documentation fails on GitHub: the feature may be newer than GitHub's version.

## Where else it renders

"Built in" means a `mermaid` block is drawn with nothing extra installed.

| Tool | Support | Notes |
| --- | --- | --- |
| GitLab | Built in | Markdown files, issues, merge requests, and wikis |
| Gitea, Forgejo | Built in | |
| Azure DevOps wiki | Built in, partial | Its docs list a limited set of types, and say to use `graph` instead of `flowchart` |
| VS Code | Built in | Drawn in the Markdown preview |
| Obsidian | Built in | |
| Notion | Built in | Use a code block with its language set to Mermaid |
| Microsoft Loop | Built in | |
| Docusaurus, Quarto | Supported | Docusaurus needs its Mermaid theme package turned on |
| JetBrains IDEs | Plugin | |
| MkDocs | Theme or plugin | Material for MkDocs supports it |
| Confluence, Jira | Marketplace app | A `mermaid` block stays as code without one |
| Bitbucket Cloud | No | Shown as code |
| Slack, Google Docs, Word, email | No | Export an image |

Support changes, so check the [official integrations list](https://mermaid.js.org/ecosystem/integrations-community.html) if a tool isn't here. Also check anywhere your README is republished, such as a package registry. It may show the source text even though GitHub draws the diagram.

### In a web page

Mermaid is a JavaScript library, so any web page can use it. This is a complete page:

```html
<!DOCTYPE html>
<html lang="en">
<body>
  <pre class="mermaid">
    flowchart LR
        Browser --> Server
  </pre>

  <script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@13/dist/mermaid.esm.min.mjs';
    // On load, replaces every element with class "mermaid" by its diagram.
    mermaid.initialize({ startOnLoad: true });
  </script>
</body>
</html>
```

## Write and preview

| Method | Good for |
| --- | --- |
| [Mermaid Live Editor](https://mermaid.live) | Quick edits with an instant preview. Can export PNG and SVG (an image format that stays sharp at any size) |
| VS Code Markdown preview | Editing a diagram inside its document |
| GitHub's **Preview** tab | The final check, because it uses GitHub's own Mermaid version |

## Export an image

For places that can't draw Mermaid, export an image. The Live Editor does this by hand. To automate it, save the diagram without the backticks in a `.mmd` file, and use the [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli) (needs Node.js):

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.svg
npx -p @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.png
```

The first run also downloads a copy of the Chrome browser, which the tool uses to draw the diagram. On a build server, make sure that download is allowed.

Keep the `.mmd` file next to the image, so the next person can edit the diagram instead of redrawing it.
