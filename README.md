# aethus.org

The main site of Ajax Benander's work on Aethic reasoning, Nexic reasoning and Miracleism: <https://aethus.org>.

Two other repositories are served under the same address: [aethic-code](https://github.com/brunchwnewton/aethic-code) (the papers, their sources, the interactive pages and the archive) and [ajax](https://github.com/brunchwnewton/ajax) (about Ajax).

## How it is put together

GitHub Pages builds the site with Jekyll. There is nothing to install.

- `css/site.css` is the one stylesheet. A page's own `<style>` block holds only what no other page has. `css/frame.css` is the bar at the top and the foot, which the archive uses too.
- `_layouts/default.html` is the frame of every page: the title, the preview for shared links, the icon, the bar at the top and the foot.
- `_includes/topnav.html` and `_includes/footer.html` are that bar and that foot.
- `_includes/on-this-page.html` is the list of contents beside a long page. A page asks for it in its front matter with `toc: h2`.
- `_includes/reading-mode.html` is the Explorer and Technical switch of the three guides.
- `_data/papers.yml` is the list of papers. The part `home` is the short list on the home page, and `rows` is what `/short-papers/` shows.
- `_data/compendium.yml` holds the entries of the compendium.
- `img/symbol.svg` is the symbol of the site, and the icons in `img/` are made from it. `img/mark.svg` is its version for small sizes, used in the bar, the foot and the tab of the browser. `symbol-black-white`, `symbol-circle` and `symbol-black` are for other grounds. The page `/supporting/icon.html` shows them all and says how the symbol is made.

A new page starts with this, and then its own content:

```
---
layout: default
title: "The title of the page"
description: "One sentence for search engines and shared links."
---
<header class="mast">
  <div class="wide">
    <h1>The title of the page</h1>
    <p class="standfirst">What the page is about, in a sentence or two.</p>
  </div>
</header>
<section><div class="wide text"><div class="prose">
  <p>The text.</p>
</div></div></section>
```

## License

The content of the site is licensed under CC BY-NC-SA 4.0, as the foot of every page says. The `LICENSE` file covers the code.
