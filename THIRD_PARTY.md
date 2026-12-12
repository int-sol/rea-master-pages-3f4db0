# Third-party material

The training log is original application code. The physique in the plan builder is adapted from openly licensed assets. Nothing here is taken from a commercial app or from a model with an unclear, personal-use, editorial, or all-rights-reserved licence.

## Shipped in the site

### MakeHuman base mesh and macro-detail targets

The male and female figures start from the MakeHuman HM08 base mesh (`base.obj`) and these targets, all released as CC0 1.0 Universal in September 2020:

- `caucasian-male-young.target`
- `caucasian-female-young.target`
- `universal-male-young-maxmuscle-averageweight.target` (applied in part, for an athletic male)
- `universal-female-young-maxmuscle-averageweight.target` (applied in part, for a lightly athletic female)

Source: https://github.com/makehumancommunity/makehuman

Licence: CC0 1.0 Universal — https://creativecommons.org/publicdomain/zero/1.0/

Official statement: https://static.makehumancommunity.org/about/license.html

Copyright holders named on the asset release: Data Collection AB (https://www.datacollection.se), Joel Palmius, and Jonas Hauquier.

What was changed for this app: helper geometry (eyes, teeth, tongue, hair, joints, genitals, and similar parts that are not the outer body) was left out, so the figure is one closed surface. Groin and nipple tips were smoothed so the figure stays modest. The fourteen muscle shapes drawn on top are original masks, not copied from another muscle map. The meshes are stored as `assets/figure-male.bin` and `assets/figure-female.bin`. CC0 does not require attribution; it is included here anyway.

The MakeHuman application source is AGPL and was not used. Only the CC0 mesh and targets were.

### three.js

The figure viewer is three.js, published under the MIT licence.

- Copyright © 2010–2024 three.js authors
- https://github.com/mrdoob/three.js
- https://github.com/mrdoob/three.js/blob/dev/LICENSE

The library is vendored as `vendor/body.js` so the page works offline.

## Considered and not included

- **BodyParts3D** (Database Center for Life Science). The current provider licence is CC BY 4.0: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/lic.html (updated 2025-02-27; a 2026-11-26 notice says this replaces older CC BY-SA 2.1 Japan headers still sitting in some OBJ files). It is a set of separate organ and muscle shells, not one continuous skin, so it was not the figure that shipped. Required credit, had it been used: "BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International".
- **Z-Anatomy**. CC BY-SA 4.0 for the project (https://github.com/Z-Anatomy/Models-of-human-anatomy), derived from BodyParts3D. The same distribution also credits inner-ear and kidney models under CC BY-NC and CC BY-NC-SA, which this app cannot ship. Not used.
- **react-body-highlighter** (MIT, © 2020 GV79, https://github.com/giavinh79/react-body-highlighter) and **react-native-body-highlighter**. Looked at only as a list of muscle names a fitness map usually offers. No SVG paths or code were copied.
- **OpenGameArt human basemeshes** by pistachio and by VideroBoy, both CC0. Too coarse (about 700–1,200 triangles) for this selector.
- **Sketchfab "Male and Female Basemeshes" study pack** and similar gallery models. The pages that were checked did not state a licence that allows reuse on a public site, so they were not downloaded.
