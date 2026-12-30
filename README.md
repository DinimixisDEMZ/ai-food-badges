# AI Food Badges

Español | [English](README.en.md)

Una forma honesta, breve y sin moralizar de decir **cómo se cocinó un proyecto**
cuando hay herramientas de IA de por medio. No clasifica mejor ni peor: solo
describe cuánta IA hubo en la receta, con comida.

La escala sigue un solo eje —quién cocinó— y se lee de un vistazo:

- **Quién decide**: diseño, criterio, alcance, revisión y aprobación.
- **Quién escribe**: implementación, sintaxis, pruebas y empaquetado.

## La carta

| Badge | Icono | Quién decide | Quién escribe | Equivalente |
| --- | --- | --- | --- | --- |
| ![Vegetariano](badges/vegetariano.svg) | zanahoria | Humano | Humano | `100% Human Code` |
| ![Integral](badges/integral.svg) | pan | Humano | Humano + IA | `AIxHuman Mixed` |
| ![Catering](badges/catering.svg) | parrilla | Humano (prompt) | IA | `AI-generated` |

Puro, mezcla o servido por la IA: **vegetariano** no lleva nada de IA,
**integral** es una mezcla de harinas (humano + IA) y **catering** te llega
hecho desde fuera tras elegir el pedido. Ninguno es mejor ni peor.

## Cómo usarlo

Pega el badge y una línea de créditos al principio del README de tu proyecto:

```markdown
![Integral](https://raw.githubusercontent.com/DinimixisDEMZ/ai-food-badges/main/badges/integral.svg)

**AIxHuman Mixed** · decisión: humana · implementación: asistida
Herramientas: DeepSeek 1214 Flash + Tencent Hy4.1 Flash · servido por un humano.
```

También puedes bajarlo a `badges/` y enlazarlo con una ruta relativa; los SVG
son planos, sin fuentes externas ni scripts. Las versiones en inglés están en
`badges/en/`.

## Entradas

### 1. [opencode-usage](https://github.com/DinimixisDEMZ/opencode-usage)

![Integral](badges/integral.svg)

**AIxHuman Mixed** · decisión: humana · implementación: asistida
Herramientas: DeepSeek 1214 Flash + Tencent Hy4.1 Flash · servido por un humano.

Extensión de GNOME Shell para la cuota de OpenCode Go, publicada en
[extensions.gnome.org](https://extensions.gnome.org/extension/12559/opencode-usage/).
Cada recorte de alcance, cada reversión y cada decisión de diseño fue humana;
la IA quitó fricción de sintaxis, catálogos, CI y verificaciones.

## Añadir tu proyecto

Abre un PR añadiendo una entrada con el badge, los dos ejes y (si quieres) los
modelos o herramientas usadas. Sin formularios obligatorios ni juicios: la
gracia es que cada quien cuente su receta.

## Colores

Todos salen de la paleta semántica de
[libadwaita](https://gitlab.gnome.org/GNOME/libadwaita/-/blob/main/src/stylesheet/_colors.scss):
`green_4` (`#2ec27e`, éxito) para vegetariano, `yellow_5` (`#e5a50a`, aviso)
para integral, `red_3` (`#e01b24`, error) para catering, sobre `dark_4`
(`#241f31`) con texto `light_2` (`#f6f5f4`).

## Iconos

La zanahoria, el pan y la parrilla vienen del
[GNOME Icon Development Kit](https://gitlab.gnome.org/Teams/Design/icon-development-kit)
(`carrot`, `bread`, `barbecue`, CC0 1.0). Los trazos van incrustados en cada
SVG para que los badges funcionen autocontenidos en GitHub.

## Licencia

Badges y textos en **CC0 1.0** (`LICENSE`): cópialos, cámbialos y sírvelos
donde quieras, sin pedir permiso ni dar crédito (aunque se agradece).
