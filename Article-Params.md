Enable features in article.

## Enable math formula render

For enable math formula render, add `katex: true` or `mathjax: true` in your article head, like:

Notice: You should enable only one `katex` or `mathjax` in a same time.

```markdown
---
title: Title
katex: true
---

$$
Your math formula
$$

```

## Disable comments on specified article

Add `commnets: false` to the article which you want to close its comments.

```markdown
---
title: Title
comments: false
---

Your content

```