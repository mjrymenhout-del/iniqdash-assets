<p align="center">
  <img src="readme/hero.jpg" alt="IniqDash Assets" width="100%">
</p>

<p align="center">
  <b>The pictures, animations and ready-made designs of IniqDash.</b><br>
  IniqDash downloads a file here only when you use it, checks it, and keeps it, so your dashboards keep working offline.
</p>

---

## What's inside

| Folder | What it holds |
|---|---|
| `img/library/` | The **image library**: 267 pictures of rooms, lights, appliances, climate, energy, security, outdoor and more |
| `img/photos/`, `img/scenes/`, `img/cameras/` | Room photos, scene pictures and demo camera stills |
| `animations/` | 79 **animations** (self-contained SVG) for widgets |
| `widgets/` | Ready-made **widget designs** for Widget Studio and the online gallery |
| `popups/` | Ready-made **popup designs**: bedroom, kitchen, living room, security |
| `fonts/` | Extra font subsets for accented letters, with their licence texts |
| `manifest.json` | Every file with its size and SHA-256, checked on every download |

## A look at the image library

<table>
  <tr>
    <td><img src="img/library/rooms/living-room.webp" alt="Living room"></td>
    <td><img src="img/library/rooms/kitchen.webp" alt="Kitchen"></td>
    <td><img src="img/library/rooms/bathroom.webp" alt="Bathroom"></td>
  </tr>
  <tr>
    <td><img src="img/library/rooms/attic.webp" alt="Attic"></td>
    <td><img src="img/library/rooms/basement-lounge.webp" alt="Basement lounge"></td>
    <td><img src="img/library/rooms/covered-patio.webp" alt="Covered patio"></td>
  </tr>
</table>

Pick them in Widget Studio for picture tiles, room cards and popup headers.

## How IniqDash uses it

Each IniqDash release uses a fixed version of these files, addressed by its tag or commit:

    https://cdn.jsdelivr.net/gh/mjrymenhout-del/iniqdash-assets@<tag or commit>/

Such an address never changes, so an installed version keeps working when newer files are added here. A file that is not in
`manifest.json`, or does not match its size and SHA-256, is never used. Files here are generated for each release: please do not
send changes to them directly; open an issue in the IniqDash repositories instead.

## The IniqDash family

<table>
  <tr>
    <td width="33%" align="center"><a href="https://github.com/mjrymenhout-del/iniqdash-dashboard"><img src="readme/family-dashboard.jpg" alt="IniqDash Dashboard"></a><br><b>IniqDash Dashboard</b><br>The standalone dashboard, with a live demo</td>
    <td width="33%" align="center"><a href="https://github.com/mjrymenhout-del/iniqdash-ha"><img src="readme/family-widget-studio.jpg" alt="IniqDash Widget Studio"></a><br><b>IniqDash Widget Studio</b><br>For Home Assistant</td>
    <td width="33%" align="center"><a href="https://github.com/mjrymenhout-del/iniqdash-assets"><img src="readme/family-assets.jpg" alt="IniqDash Assets"></a><br><b>IniqDash Assets</b><br>Pictures, animations and designs (this repository)</td>
  </tr>
</table>

## Licences

Your use of these files is governed by [NOTICES.md](NOTICES.md): the project artwork (including the image library, the animations
and the designs) is under the Mozilla Public License 2.0 ([LICENSE](LICENSE)); fonts and photographs keep their own licences.
Copyright © 2026 Marcel Rymenhout and IniqDash contributors.
