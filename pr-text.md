Hi! Credit first: this idea is yours. 🌱 It comes straight from the little 3D tent in your PPFD card. You planted the seed, I kept watering it, and it got a bit out of hand: now it has fans, pumps, hoses and room for 36 plants. No nutrient burn so far. 😄

So here is our Santa Claus gift for you 🎅🎁: your own idea, fully grown and ready to harvest. Seriously, thank you very much for giving me the germ of it. **Merry Christmas and happy holidays to you and everyone growing with this project!** 🎄

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/tent.gif" width="718" alt="The tent in 3D, live: fans turn, one pump waters one pot, then the next"></p>

## What it is

**Your whole tent in 3D, live.** It finds the devices the integration already knows and draws them: lights shine at their brightness, fans turn at their speed, and the water runs while the pump does. It works for any mix of controllers, and for **soil, coco and hydroponics**.

It comes in two forms: an optional **3D tab in your main card**, and a **card of its own** (`custom:spider-tent-3d-card`).

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/ha-tab.jpg" width="760" alt="The 3D tab inside the main card, in Home Assistant"></p>

## How to turn it on

<table>
<tr>
<td width="42%" valign="top"><b>As a tab of the main card</b><br>Settings → Devices → <b>Show 3D tab</b>.<br>Off by default, like PPFD and Time-lapse. It can also be the tab the card opens on.<br><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/enable-tab.jpg" width="340" alt="The Show 3D tab switch"></td>
<td valign="top"><b>As a card of its own</b><br>Add the <i>Spider Tent 3D Card</i> from the card picker. No YAML needed.<br><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/card-editor.jpg" width="470" alt="The visual editor of the card"></td>
</tr>
</table>

## It draws what you have

The same card with six different installations:

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/setup-full.jpg" width="400" alt="Everything it supports"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/setup-big.jpg" width="400" alt="A large room with 36 plants and two panels"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/setup-tomato.jpg" width="400" alt="Tomatoes in an open room"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/setup-ports.jpg" width="400" alt="One light and one exhaust"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/setup-light.jpg" width="400" alt="Only one SE light"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/setup-tiny.jpg" width="400" alt="A tiny tent with a bit of everything"></td></tr>
</table>

Up close:

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/close-a.jpg" width="400" alt="Up close: the light on its hangers, carbon filter, exhaust fan and duct"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/close-d.jpg" width="400" alt="Up close: clip fans on the tent poles and the display panel"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/close-b.jpg" width="400" alt="Up close: four pumps in a row, hoses and the water tank"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/close-c.jpg" width="400" alt="Up close: dehumidifier, air conditioner, air purifier and power strip"></td></tr>
</table>

| It finds | It draws |
|---|---|
| Lights (panel, light controller, SE) | The real fixture size, with a light cone that follows the brightness |
| Fans and exhaust | Blades at their speed, moving air, carbon filter and duct, each fan the kind you have |
| Heater, humidifier, dehumidifier | Their state and alerts: tank empty, tank full |
| Soil probes | One plant per probe, with its moisture |
| Air and PPFD sensors, display panel | Their readings; the panel shows them on its own screen |
| AC5 / AC10 strips, S-Stations | The strip, and **what is plugged into it**: pumps, AC, CO2, purifier, air pump, chiller, dosing pump, fans… |
| Pumps | The tank, and hoses to the plants each pump waters |

Controllers report every port they have, so ports with nothing plugged in are left out by default.

Hoses and cables are laid the way an installer would do it: side by side along the wall and between the rows, and round the back of the tent.

## Your fans, your duct, your pots

**Nine kinds of fans** to choose from. They turn and swing at their real speed, and clip fans take hold of the nearest tent pole by themselves.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/fans.jpg" width="760" alt="The nine fans: clip fans in two sizes, small clip fan, axial, wall, pedestal, tower, box and floor fan"></p>

**The exhaust duct goes where yours goes.** Drag its end in *Arrange*: it stretches, bends and leaves the tent there. In black, soundproof or silver.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/duct.gif" width="560" alt="The end of the duct is dragged from the roof to the side and to the back of the tent, and the duct follows"></p>

And **fabric pots** in black, beige or white:

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/pots.jpg" width="760" alt="The same tent with black, beige and white fabric pots"></p>

## Hydroponics too

Pick your **growing system** and the card draws it with its water, roots, pipes and air lines. Bubbles rise while the air pump runs, and water flows while the water pump does.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro.gif" width="680" alt="Connected buckets: water goes round, bubbles rise in every bucket"></p>

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-dwc.jpg" width="400" alt="Bubble buckets, DWC"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-rdwc.jpg" width="400" alt="Connected buckets, RDWC, with a chiller"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-nft.jpg" width="400" alt="Lettuce in channels, NFT, with a dosing pump"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-flood.jpg" width="400" alt="Flood table, ebb and flow"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-raft.jpg" width="400" alt="Floating raft"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-aero.jpg" width="400" alt="Mist box, aeroponics"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-valve.jpg" width="400" alt="Self-filling pots without a pump"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/hydro-drain.jpg" width="400" alt="Coco on a table, drain water goes back to the tank"></td></tr>
</table>

The **pH, EC, temperature and level** of the water can come from any sensor in Home Assistant, whatever its brand.

## Dressed for the holidays

A tent deserves a party too. 🎉 There are ten sets of decorations: garlands and lights on the tent, a few pieces around it, ornaments on the plants, and even a Santa hat on the water tank.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-christmas.gif" width="600" alt="Christmas: snow falls, the lights blink, a tree, a snowman and presents next to the tent"></p>

<table>
<tr><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-newyear.jpg" width="265" alt="The tent decorated for New Year"><br><b>New Year</b></td><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-lunar.jpg" width="265" alt="The tent decorated for Lunar New Year"><br><b>Lunar New Year</b></td><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-valentine.jpg" width="265" alt="The tent decorated for Valentine's Day"><br><b>Valentine's Day</b></td></tr>
<tr><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-patrick.jpg" width="265" alt="The tent decorated for St. Patrick's Day"><br><b>St. Patrick's Day</b></td><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-easter.jpg" width="265" alt="The tent decorated for Easter"><br><b>Easter</b></td><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-eid.jpg" width="265" alt="The tent decorated for Eid al-Fitr"><br><b>Eid al-Fitr</b></td></tr>
<tr><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-halloween.jpg" width="265" alt="The tent decorated for Halloween"><br><b>Halloween</b></td><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-dead.jpg" width="265" alt="The tent decorated for Day of the Dead"><br><b>Day of the Dead</b></td><td align="center" width="33%"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-diwali.jpg" width="265" alt="The tent decorated for Diwali"><br><b>Diwali</b></td></tr>
</table>

**Off by default.** Turn it on under Settings → **Holiday decorations**: choose one, or *Automatic*, which decorates the tent when the day comes, going by the date and the country set in Home Assistant.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/holiday-setting.jpg" width="450" alt="The Holiday decorations setting, on Automatic. Today: Christmas"></p>

Every piece on the floor can be moved or hidden, and they go with any tent size and growing system.

## How to set it up

Everything is on the card's own **Settings** tab, and every change shows at once. If the PPFD card is already set up, its tent size, light and heights are taken over.

<table>
<tr>
<td valign="top"><b>Tent, plants, growing system</b><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/settings-1.jpg" width="270" alt="Settings: tent, plants and growing system"></td>
<td valign="top"><b>Devices, lights and air</b><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/settings-2.jpg" width="270" alt="Settings: devices found, lights and air"></td>
<td valign="top"><b>Outlets, tank, water readings</b><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/settings-3.jpg" width="270" alt="Settings: outlets, water tank and water readings"></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><b>Arrange</b>: drag anything to where it really stands, or use the sliders. Hoses and cables follow.<br><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/arrange.jpg" width="390" alt="Arrange mode with the water tank selected"></td>
<td valign="top"><b>Tap an item</b> to see its values and open it in Home Assistant.<br><br><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/water.jpg" width="390" alt="Details of the water tank: pH, EC, temperature and level"></td>
</tr>
</table>

## On the phone, from above, by day and by night

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/phone-view.jpg" width="250" alt="On a phone: the 3D tab"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/phone-info.jpg" width="250" alt="On a phone: details of a plant"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/phone-set.jpg" width="250" alt="On a phone: settings"></td></tr>
</table>

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/view-top.jpg" width="400" alt="Top view"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/view-side.jpg" width="400" alt="Side view"></td></tr>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/ha-dark.jpg" width="400" alt="Dark theme"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/0c965e989bad20ea440207a1bf6b1c2450e7ffe3/ha-light.jpg" width="400" alt="Light theme"></td></tr>
</table>

## Safe to merge

- **It never switches anything.** The only service it calls is `sf.set_card_option`, to save its settings (`tent3d:<card_id>`; the tab switch is `tent3d_tab`).
- **No Python changes.** The other cards keep their tags, keys and behaviour.
- **No new library.** It uses the bundled `three.min.js`, loaded only when the view is opened. The bundle grows by about 285 KB. `@types/three` is a development dependency (types only).
- **Light on the device.** It draws only while it is on screen and something moves, at most 30 fps, and lowers its detail by itself on a slow device.
- **All six languages**, metric and imperial.
- No brand logos or third-party models: everything is drawn in code.

<details>
<summary><b>How it was tested</b></summary>

- **Card tests: 1518 passed** (201 new). They use the real three.js with a renderer that draws nothing and count what is not freed. One of them puts a card through a random life of changes and checks that it ends up showing exactly what a freshly opened one shows. Others check that no hose runs under a plant that is not its own, that the duct reaches its end from anywhere without a kink, that the faces of every model look outwards, and that every holiday draws on every installation.
- **Real Home Assistant 2025.12 frontend**, with simulated entities: normal, sections and panel views, as a tab, 48 view changes, saving and reloading, the more-info dialog, light and dark theme.
- **Real browsers, headless:** Chrome (also WebGL 1 only, WebGL off, lost contexts, 20 cards on one page, touch, full screen) and WebKitGTK, the engine family of Safari.
- **Python suite: 1340 passed** on Python 3.14 with HA 2026.12.3; `ruff` is clean.
- **Not tested yet:** a physical iPhone / iPad, and Firefox.

</details>

<details>
<summary><b>Notes for you</b></summary>

- Card version is 1.3.0. I left `manifest.json` alone and put the changelog under **Unreleased**, so you can number it as you like.
- Docs: README section with screenshots, `info.md`, `card-src/README.md` (architecture) and `CHANGES.md`.
- **The second commit is not about the 3D card.** Your Python 3.14 tests started failing with habluetooth 10.0.0 (released Dec 20). `main` fails the same way, so you would have hit it on your next push. It is a one-line fix in `validate.yml`; drop that commit if you prefer to fix it your own way.
- All the data in the pictures is made up.

</details>

Names, defaults and texts are easy to change. Tell me what you would like different and I'll update the PR. 🎄
