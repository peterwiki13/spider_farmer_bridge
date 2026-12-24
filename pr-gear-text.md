Thank you for merging #46 so fast, and for the kind words! 🎄

While you were looking at it, we kept watering. This is the second harvest: **the very gear you have, CO₂, many more plants, and a lighter engine.** It builds on what is in `main` now. There is no hurry: #46 stands on its own for your release.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-mix.jpg" width="720" alt="A tent with eight different plants: sativa, purple, indica, white and autoflowering ones, a tomato, a chili pepper and an orchid"></p>

## Which heater is yours?

Until now there was one model for each kind of device. Now there are **about a hundred models of 40 kinds**, for what is plugged into an outlet and for what you add by hand. A heater can be a ceramic one, an oil radiator or a heat mat; an air conditioner a portable one, a split on the wall or one in a window.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/kinds-climate.jpg" width="860" alt="Climate and air: six heaters, five humidifiers, four dehumidifiers, four air conditioners, four air purifiers and five exhaust fans"></p>

<details>
<summary><b>Water, hydroponics and fish</b> (30 models)</summary>
<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/kinds-water.jpg" width="860" alt="Water: pumps, air pumps, water heaters, chillers, dosing pumps, UV lamp, reverse osmosis, filters, mixer, pH and EC meter, automatic top-up, fish tanks and their filters, fish feeder"></p>
</details>

<details>
<summary><b>Living soil, seedlings, control, safety and harvest</b> (28 models)</summary>
<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/kinds-grow.jpg" width="860" alt="Worm composters, compost tea brewers, watering cone, tensiometer, sprayers, sticky trap, propagator, cloning machine, thermostat, timer, control cabinet, displays, UPS, smoke detector, fire extinguisher, water leak sensor, drying net, trimmer, scale, extra lights and sulfur vaporizer"></p>
</details>

Each one finds its place by itself, on the floor, on a wall, on the rim of the tank or over the plants, with its hoses joined. What is on, runs: fans turn, heaters glow, fish swim. The kind is still read from the name of the outlet; the model is one more menu in the settings.

That makes room for aquaponics and living soil:

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-aqua.jpg" width="400" alt="Aquaponics: fish tank, biofilter, and lettuce, kale and basil on a floating raft"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-soil.jpg" width="400" alt="Living soil: tomatoes, peppers, eggplant and strawberries in fabric pots, a worm composter and a compost tea brewer"></td></tr>
</table>

## CO₂, with its warning

One to four cylinders in their rack, regulator, solenoid valve, flow meter, and the ring over the plants. The gas flows while the valve is open. The card works out **how long the gas lasts**, and **warns when the tent holds too much**.

<table>
<tr><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-co2-close.jpg" width="400" alt="Up close: two CO₂ cylinders, manifold, regulator with two gauges, solenoid valve and flow meter"></td><td><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-co2-info.jpg" width="300" alt="Details of the CO₂ supply: valve closed, 950 ppm in the tent, two cylinders of 10 kg, 3 litres a minute, 60 hours with the valve open"></td></tr>
</table>

It only shows. It never opens or closes the valve.

## Plants that look like yours

**Six varieties** of the flowering plant and **seventeen others**, from tomatoes and strawberries to orchids and mushrooms. They grow with the height you set, ripen with the planting plan, and any pot can hold a plant of its own.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/plants.jpg" width="760" alt="Hybrid, indica, sativa, purple, white and autoflowering plants, a topped canopy, a vegetative plant, tomato, bell pepper, chili pepper, eggplant, cucumber, strawberries, two lettuces, kale, basil, mint, orchid, monstera, cactus, microgreens, mushrooms and a seedling"></p>

## The two ducts of a dehumidifier

A dehumidifier can stand beside the tent and dry it through two ducts. Drag the end of each one to where yours goes, as with the exhaust.

<p align="center"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-ducts.jpg" width="480" alt="A dehumidifier beside the tent: one duct draws the damp air out, the other blows the dry air in"></p>

## Lighter, not heavier

The same picture before and after, on a slow computer without a graphics card:

| | Faces drawn | Time per frame |
|---|---|---|
| A small tent, four plants | 163,500 → 161,000 | 270 → 246 ms |
| Everything it supports | 290,000 → 207,700 | 413 → 363 ms |
| A large room, 36 plants | 181,800 → 155,800 | 382 → 393 ms |

The plants have far more detail and cost about the same, or less. Each one is drawn twice, simply and in full, and the full one only appears when you zoom in close enough to see the difference.

The bundle grows by 166 KB (63 KB compressed). No new library.

## Also fixed

- A finger that scrolls the settings no longer moves a slider by accident.
- The first view leaves room for wide things beside the tent, so that nothing is cut off.

## Nothing to set up again

Everything people save with #46 carries over. I compared both versions with 4,000 random setups: no setting is lost, and what was dragged somewhere stays there.

<details>
<summary><b>How it was tested</b></summary>

- **Card tests: 1677 passed** (159 new). Every model and every plant is checked: no broken or inside-out faces, it keeps to its floor, and it is not too heavy. One test puts a card through a random life of changes, now with models, plants and CO₂ too, and checks that it ends up showing exactly what a freshly opened one shows.
- **Real Home Assistant 2025.12**, with simulated entities: as a tab and as a card, on a computer and on a phone, light and dark theme, saving models, plants, CO₂ and ducts and opening the page again.
- **Chrome, headless:** 20 installations, 30 changes of tab, 300 updates, 20 cards on one page, WebGL 1 only, WebGL off, lost contexts, mouse, touch, full screen, all six languages.
- No Python changes.
- **Not tested yet:** a physical iPhone or iPad, and Firefox.

</details>

<details>
<summary><b>Notes for you</b></summary>

- The changelog lines are under **Unreleased**, next to those of #46. If you release #46 first, tell me and I'll move them.
- `card-src/README.md` tells how to add a model or a plant: one line in the catalog, its drawing and its name. The tests then check it by themselves.
- No brand logos or third-party models: everything is drawn in code. All the data in the pictures is made up.

</details>

**With this, the 3D tent is finished on our side.** Names, defaults and texts are easy to change: tell me what you would like different and I'll do it.

Merry Christmas! 🎅🎁
