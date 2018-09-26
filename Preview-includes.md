In page content you can use special includes for colors and patterns.

## Colors

If you creating page with colors you probably would like to preview color with name to readers. See [how it looks like in our demo](https://lundegaard.github.io/design-system-template/styles/color.html).

For similar representation you can place similar include in content of Markdown file:

```
{% include color-preview.html name="Primary color" hexcode="#337DBD" %}
```

## Live previews in text

Similar to colors you can include patterns previews inside text. See how it used in [typography](https://lundegaard.github.io/design-system-template/styles/typography.html) page and [iconography](https://lundegaard.github.io/design-system-template/styles/iconography.html).

Syntax is. If you want border around pattern preview remove border=false atribute.

```
{% include pattern-live-preview.html pattern_path="_patterns/typography/typo.html" border=false %}
```