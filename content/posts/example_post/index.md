---
title: "Example Post"
summary: "An example post summary"
date: 2026-05-14
showHero: true # shows featured.jpg
imagePosition: 50% 30%
showTableOfContents: true # Displays a table of contents on the RHS!
draft: true
---
## KaTeX
{{< katex >}}
\(f(a,b,c) = (a^2+b^2+c^2)^3\)   
When life gives you lemons, make lemonade.
## Lead
{{< lead >}}
When life gives you lemons, make lemonade.
{{< /lead >}}

## Tabs
{{< tabs >}}

    {{< tab label="Windows" >}}
    Install using Chocolatey:

    ```pwsh
    choco install vscode.install
    ```

    or install using WinGet

    ```pwsh
    winget install -e --id Microsoft.VisualStudioCode
    ```
    {{< /tab >}}

    {{< tab label="macOS" >}}
    ```bash
    brew install --cask visual-studio-code
    ```
    {{< /tab >}}

    {{< tab label="Linux" md=false >}}
    {{< alert >}}See [documentation](https://code.visualstudio.com/docs/setup/linux#_install-vs-code-on-linux).{{< /alert >}}
    {{< /tab >}}

{{< /tabs >}}
### Subheading
text
#### Subsubheading
text

## Footnotes

This is a sentence with a referenced footnote.[^1]

This is a sentence with an inline footnote.^[This footnote is defined inline.]

[^1]: This is the referenced footnote content.

## Collapsible Code

<details>
<summary>config.json</summary>

```json
{
  "name": "example",
  "version": "1.0.0",
  "settings": {
    "debug": false,
    "timeout": 30,
    "retries": 3
  }
}
```

</details>