---
html_theme.sidebar_secondary.remove: true
---

```{include} ../README.md
:end-before: <!-- README only content.
```

How the documentation is structured
-----------------------------------

Documentation is split into [four categories](https://diataxis.fr), also accessible from links in the top bar.

<!-- https://sphinx-design.readthedocs.io/en/latest/grids.html -->

::::{grid} 2
:gutter: 4

:::{grid-item-card} {material-regular}`directions_walk;2em`
:footer: Tutorials for installation and typical usage. New users start here.

```{toctree}
:maxdepth: 2
tutorials
```
:::

:::{grid-item-card} {material-regular}`directions;2em`
:footer: Practical step-by-step guides for the more experienced user.

```{toctree}
:maxdepth: 2
how-to
```
:::

:::{grid-item-card} {material-regular}`info;2em`
:footer: Explanations of how it works and why it works that way.

```{toctree}
:maxdepth: 2
explanations
```
:::

:::{grid-item-card} {material-regular}`menu_book;2em`
:footer: Technical reference material including APIs and release notes.

```{toctree}
:maxdepth: 2
reference
```
:::

::::
