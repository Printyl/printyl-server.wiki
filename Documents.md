What is a document?
Printyl defines documents in another way you might think.

In Printyl a document is a type that consists of a **LaTeX template** file with placeholders and a **form** that defines all placeholders.

Let's explain this with a minimal example.

> **Note:** The implementation of the following is not relevant for the client, because it only communicates over the API using JSON.

## Minimal Example

We want a minimal LaTeX file with editable content and chapter name:

```latex
% \documentclass{article}                           % Specify documentclass="article" without options
% \documentclass[<fontSize>, <paperSize>]{article}  % Specify documentclass="article" with 2 options
\documentclass[12pt, a4paper]{article}

\begin{document}

    \chapter{ {{ chapter }} }

    {{ content-1 }}

\end{document}
```

As you can see, placeholders are declared with `{{ placeholder name }}` syntax and defined in the form file:

```yaml
template:
  name: template-1
  description: Minimal LaTeX file with text content.
  fields:
    chapter:
      type: string
      length: 100
      multiline: false
    content-1:
      type: string
      length: -1 # no length limit
      multiline: true
```
