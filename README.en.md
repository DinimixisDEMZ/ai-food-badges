# AI Food Badges

[Español](README.md) | English

An honest, short and non-judgmental way to say **how a project was cooked**
when AI tools were involved. It does not rank better or worse: it simply
describes how much AI went into the recipe, with food.

The scale follows one axis —who cooked— and reads at a glance:

- **Who decides**: design, scope, criteria, review and approval.
- **Who writes**: implementation, syntax, tests and packaging.

## The menu

| Badge | Icon | Who decides | Who writes | Equivalent |
| --- | --- | --- | --- | --- |
| ![Vegetarian](badges/en/vegetarian.svg) | carrot | Human | Human | `100% Human Code` |
| ![Integral](badges/en/integral.svg) | bread | Human | Human + AI | `AIxHuman Mixed` |
| ![Catering](badges/en/catering.svg) | grill | Human (prompt) | AI | `AI-generated` |

Plain, mixed or served by AI: **Vegetarian** has no AI at all, **Integral** is
a blend of flours (human + AI) and **Catering** arrives ready-made after you
place the order. None is better or worse than the others.

## How to use it

Paste the badge and a credit line at the top of your project's README:

```markdown
![Integral](https://raw.githubusercontent.com/DinimixisDEMZ/ai-food-badges/main/badges/en/integral.svg)

**AIxHuman Mixed** · decision: human · implementation: assisted
Tools: DeepSeek 1214 Flash + Tencent Hy4.1 Flash · served by a human.
```

You can also download it into `badges/` and link it relatively; the SVGs are
flat, with no external fonts or scripts. Spanish versions live in `badges/`.

## Entries

### 1. [opencode-usage](https://github.com/DinimixisDEMZ/opencode-usage)

![Integral](badges/en/integral.svg)

**AIxHuman Mixed** · decision: human · implementation: assisted
Tools: DeepSeek 1214 Flash + Tencent Hy4.1 Flash · served by a human.

A GNOME Shell extension for OpenCode Go quota, published on
[extensions.gnome.org](https://extensions.gnome.org/extension/12559/opencode-usage/).
Every scope cut, revert and design decision was human; AI removed friction in
syntax, catalogs, CI and checks.

## Add your project

Open a PR adding an entry with the badge, the two axes and (optionally) the
models or tools used. No mandatory forms, no judgment: the fun is letting
everyone tell their own recipe.

## Colors

All come from libadwaita's semantic
[palette](https://gitlab.gnome.org/GNOME/libadwaita/-/blob/main/src/stylesheet/_colors.scss):
`green_4` (`#2ec27e`, success) for Vegetarian, `yellow_5` (`#e5a50a`, warning)
for Integral, `red_3` (`#e01b24`, error) for Catering, over `dark_4`
(`#241f31`) with `light_2` (`#f6f5f4`) text.

## Icons

Carrot, bread and grill come from the
[GNOME Icon Development Kit](https://gitlab.gnome.org/Teams/Design/icon-development-kit)
(`carrot`, `bread`, `barbecue`, CC0 1.0). Paths are embedded in each SVG so
the badges are self-contained on GitHub.

## License

Badges and texts are **CC0 1.0** (`LICENSE`): copy, change and serve them
anywhere, with no permission or credit required (though credit is appreciated).
