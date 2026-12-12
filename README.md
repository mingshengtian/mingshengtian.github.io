# Mingsheng Tian — Homepage

A plain HTML/CSS academic homepage served by GitHub Pages at https://mingshengtian.github.io/.
No build step and no web fonts, so it loads quickly everywhere (including mainland China).

## Files

- `index.html`: homepage (About, Research with selected papers, Education, Honors).
- `publications.html`: full publication list, grouped by year.
- `assets/css/style.css`: all styling. The one accent colour is `--navy`.

## Adding a paper

Copy an existing `<li class="pub">` block:

```html
<li class="pub">
  <span class="pub-title">Paper Title</span>
  <p class="pub-authors"><b>M. Tian</b><sup>*</sup>, A. Author<sup>*</sup>, and B. Author</p>
  <p class="pub-venue"><a class="journal" href="https://doi.org/...">Physical Review Letters</a> <span class="num"><b>135</b>, 000000 (2026)</span><span class="pub-extra"><a href="https://arxiv.org/abs/XXXX.XXXXX">arXiv</a></span></p>
</li>
```

`<sup>*</sup>` marks equal contribution and `<sup>†</sup>` a corresponding author (`<sup>*,†</sup>` for both). After changing the CSS, bump the `?v=` number where it is linked in both HTML files
so browsers pick up the new version.
