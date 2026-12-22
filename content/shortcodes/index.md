+++
title = "Template components"
date = "2022-10-20"
description = "Using Tera components in the Kita theme."
draft = true
[taxonomies]
tags = ["markdown", "css", "html"]
[extra]
mermaid = true
+++

Zola 0.23 replaces shortcodes with [Tera components](https://keats.github.io/tera/#components).

## Mermaid

To use Mermaid in your page, you have to set `extra.mermaid = true` in the frontmatter of page.

```markdown
+++
title = "Your page title"

[extra]
mermaid = true
+++
```

Use the `mermaid` component like this:

```markdown
{% raw %}{% <mermaid> %}

graph TD;
A-->B;
A-->C;
B-->D;
C-->D;

{% </mermaid> %}{% endraw %}
```

This will be rendered as:

{% <mermaid> %}

graph TD;
A-->B;
A-->C;
B-->D;
C-->D;

{% </mermaid> %}

You can also wrap the diagram in a fenced code block. The `mermaid` component strips the fences.

The code block prevents formatter from breaking mermaid's formatting.

````markdown
{% raw %}{% <mermaid> %}

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```

{% </mermaid> %}{% endraw %}
````

This will be rendered as:

{% <mermaid> %}

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```

{% </mermaid> %}

## Admonition

The `admonition` component displays a notice:

```markdown
{% raw %}{% <admonition type="tip" title="tip"> %}
The `tip` admonition.
{% </admonition> %}{% endraw %}
```

The `admonition` component supports 12 types:

{% <admonition type="note" title="note"> %}
The `note` admonition.
{% </admonition> %}

{% <admonition type="abstract" title="abstract"> %}
The `abstract` admonition.
{% </admonition> %}

{% <admonition type="info" title="info"> %}
The `info` admonition.
{% </admonition> %}

{% <admonition type="tip" title="tip"> %}
The `tip` admonition.
{% </admonition> %}

{% <admonition type="success" title="success"> %}
The `success` admonition.
{% </admonition> %}

{% <admonition type="question" title="question"> %}
The `question` admonition.
{% </admonition> %}

{% <admonition type="warning" title="warning"> %}
The `warning` admonition.
{% </admonition> %}

{% <admonition type="failure" title="failure"> %}
The `failure` admonition.
{% </admonition> %}

{% <admonition type="danger" title="danger"> %}
The `danger` admonition.
{% </admonition> %}

{% <admonition type="bug" title="bug"> %}
The `bug` admonition.
{% </admonition> %}

{% <admonition type="example" title="example"> %}
The `example` admonition.
{% </admonition> %}

{% <admonition type="quote" title="quote"> %}
The `quote` admonition.
{% </admonition> %}

## Gallery

The `gallery` component displays the page’s JPG and PNG assets as clickable thumbnails.

It's from [Zola documentation](https://www.getzola.org/documentation/content/image-processing/)

```markdown
{% raw %}{{ <gallery /> }}{% endraw %}
```

{{ <gallery /> }}
