[Español](README.md) | English

# AI Food Badges

An honest, short and non-judgmental way to say **how a project was cooked**
when AI tools were involved. It does not rank better or worse: it simply
describes who did what, with food.

The idea splits two axes, because «did an AI write this?» is almost never a
yes/no question:

- **Who decides**: design, scope, criteria, review and approval.
- **Who writes**: implementation, syntax, tests and packaging.

## The menu

| Badge | Icon | Who decides | Who writes | Equivalent |
| --- | --- | --- | --- | --- |
| ![Integral](badges/en/integral.svg) | bread | Human | Human | `100% Human Code` |
| ![Vegetarian](badges/en/vegetarian.svg) | carrot | Human | Human + AI | `AIxHuman Mixed` |
| ![Carnivore](badges/en/carnivore.svg) | grill | Human (prompt) | AI | `AI-generated` |
| ![Vegan Total](badges/en/vegan.svg) | fruit (custom) | Human | Human, no frameworks | `Zero Dependency Code` |

Vegetarian is the most common and most interesting case: AI helps in the
kitchen, but the human picks the recipe, tastes the dish and decides what gets
served. Carnivore is neither a sin nor a compliment: just a different recipe.

## How to use it

Paste the badge and a credit line at the top of your project's README:

```markdown
![Vegetarian](https://raw.githubusercontent.com/DinimixisDEMZ/ai-food-badges/main/badges/en/vegetarian.svg)

**AIxHuman Mixed** · decision: human · implementation: assisted
Tools: DeepSeek 1214 Flash + Tencent Hy4.1 Flash · served by a human.
```

You can also download it into `badges/` and link it relatively; the SVGs are
flat, with no external fonts or scripts.

## Entries

### 1. [opencode-usage](https://github.com/DinimixisDEMZ/opencode-usage)

![Vegetarian](badges/en/vegetarian.svg)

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
`green_4` (`#2ec27e`, success) for Integral, `yellow_5` (`#e5a50a`, warning)
for Vegetarian, `red_3` (`#e01b24`, error) for Carnivore and `--accent-blue`
(`#3584e4`) for Vegan Total, over `dark_4` (`#241f31`) with `light_2`
(`#f6f5f4`) text.

## Icons

Bread, carrot and grill come from the
[GNOME Icon Development Kit](https://gitlab.gnome.org/Teams/Design/icon-development-kit)
(`bread`, `carrot`, `barbecue`, CC0 1.0); the fruit for Vegan Total was drawn
for this repo in the same Grappa style. Paths are embedded in each SVG so the
badges are self-contained on GitHub.

## License

Badges and texts are **CC0 1.0** (`LICENSE`): copy, change and serve them
anywhere, with no permission or credit required (though credit is appreciated).
