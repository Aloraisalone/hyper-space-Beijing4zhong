# Hyper Space · Beijing No. 4 High School

Walk through the three arches of the old school gate and explore Beijing No. 4 High School in pixel art. Visit the hexagonal classrooms, follow the paths through the courtyard, or head to the basketball courts to meet the team.

![Isometric view of the school grounds, with the old gate, teaching courtyard and running track](https://cdn.jsdelivr.net/gh/Aloraisalone/hyper-space-Beijing4zhong@8da76d175d96ed60b6642a8aa1cde3788722cb17/public/assets/coherent/overview-sizhong.png)

## Explore the campus

The map connects **11 buildings and 4 outdoor landmarks**. Pick a destination on the map to read about it, or browse all 15 illustrations in the gallery. Six fictional characters have their own spots around campus.

| Old school gate | Hexagonal classrooms | Former principal’s office |
| :---: | :---: | :---: |
| ![Old school gate](https://cdn.jsdelivr.net/gh/Aloraisalone/hyper-space-Beijing4zhong@8da76d175d96ed60b6642a8aa1cde3788722cb17/public/assets/coherent/portrait-main-gate-v1.png) | ![Hexagonal classrooms](https://cdn.jsdelivr.net/gh/Aloraisalone/hyper-space-Beijing4zhong@8da76d175d96ed60b6642a8aa1cde3788722cb17/public/assets/coherent/portrait-honeycomb-classrooms-v1.png) | ![Former principal’s office](https://cdn.jsdelivr.net/gh/Aloraisalone/hyper-space-Beijing4zhong@8da76d175d96ed60b6642a8aa1cde3788722cb17/public/assets/coherent/portrait-historic-office-v1.png) |

## Run locally

Install [Node.js](https://nodejs.org/) 22.13 or later. From the repository root, run the following commands.

```sh
npm --prefix base ci --ignore-scripts --no-audit --no-fund
npm start
```

Open [the campus in your browser](http://127.0.0.1:4294/), choose a character and save your outfit. You can explore as a guest without an account.

| Action | Controls |
| --- | --- |
| Walk | WASD or arrow keys |
| Pan the map | Click and drag |
| Inspect a place | Select a building or landmark |
| Follow a route | Choose a destination and start the guided tour |

## Characters

Try one of four outfits or mix and match 44 parts. A camera, a basketball or a guide flag makes your character easy to spot from any direction.

<img src="https://cdn.jsdelivr.net/gh/Aloraisalone/hyper-space-Beijing4zhong@8da76d175d96ed60b6642a8aa1cde3788722cb17/public/assets/avatars-sizhong/eight-view-board.png" alt="Four character outfits shown from eight directions" width="576">

## Development

Edit [the campus design](data/sizhong-design.mjs) to change buildings and landmarks. Rebuild the scene after geometry changes so the artwork, depth map and walking routes stay aligned.

| Command | Purpose |
| --- | --- |
| `npm run build` | Generate campus data, scene tiles, portraits and character sprites |
| `npm test` | Run the regression suite |
| `npm run verify` | Check 210 routes between destinations and validate the scene files |
