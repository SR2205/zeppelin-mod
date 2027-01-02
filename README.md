# Zeppelin P class for DCS World

*The German Navy's L 13 of 1915, to fly yourself.*

![L 13 under way](docs/ship.jpg)

A free, fan-made mod for [DCS World](https://www.digitalcombatsimulator.com): 536 feet of airship with twelve crew stations, controls you can click, bombs, seven machine guns, and a crew that answers your orders. You can command her from the order board, or take the wheel yourself.

**[Download the newest version](../../releases/latest)** (one zip, about 470 MB)

Version 0.18.4 is a test version, tried with DCS 2.9.34.31370. It needs no other module.

## New in this version

- **Four missions in the download.** A calm first flight on the free Caucasus map, a radio exercise, and the two night raids below. The last three need the Normandy 2.0 map.
- **Find your way by radio.** Tune the receiver to the stations at home, take their bearings with a stopwatch, as in 1915, and lay them on the chart table with two threads. Where they cross, there you are. One click sits you down at either table. Or ask home with the Morse key.
- **Damage control inside the hull.** Walk along the gas cells, patch the holes, shut the taps of petrol tanks that leak, and spray out glowing cloth before the gas catches.
- **A chart table that works**, with charts of 1915 for the Normandy and the Caucasus map, and a blank grid for every other map. Click a flag, lay the thread, click again.
- **A night raid found by radio**, for the Normandy map: find out where you are, bomb a depot on the coast, and get away over the sea.
- **A night raid on Paris for several players**, for the Normandy 2.0 map: five Zeppelins under a full moon, and every airfield around the city open for the defenders. The fire bombs burn where they fall.
- **The trim board.** Let the elevator man keep her in balance with gas and water, or do it yourself. He writes the sum on his sheet.
- **An enemy of her own time.** A British 3-inch anti-aircraft gun and a searchlight, as ground units for your own missions. In our night missions their crews hear your engines, turn the light on you and fire.
- **Fire you can see from outside**, with a trail of smoke, and engines that burn.
- **A better bomb sight**, moved forward so that you can watch your bombs hit, and a bubble level in a glass tube.
- **Calmer flight**, for you and for Zeppelins flown by the computer, and petrol gauges that work.
- **Clearer sounds** for bullet hits and engine backfires, and **new pictures** for the menu and the loading screen.
- **The mouse cursor is on from the start**, and so are the lamps when a mission begins in the dark.

Coming later: searchlights that sweep the sky, and a ground crew.

## Installing

Close DCS and unpack the zip first: right click it, then **Extract All**. Then take one of two ways.

### The John Method

Double click `Zeppelin Installer.exe`. It finds your DCS folder, shows you where the Zeppelin will go, and does the rest with one click. It also takes her out again. The method is named after our friend John, a man of good taste who knows that a commander's time belongs on the bridge.

If Windows shows a blue window, "Windows protected your PC", that's because this is a free hobby program without a paid signature. Click **More info**, then **Run anyway**, or install by hand.

### By hand

1. Copy the folder `ZeppelinP` into `Saved Games\DCS\Mods\aircraft`. If `Mods` or `aircraft` is missing, make it.
2. It's right when this file exists: `Saved Games\DCS\Mods\aircraft\ZeppelinP\entry.lua`

To remove her, delete that folder.

The first flight takes longer to load, because DCS prepares the new surfaces once.

## Your first flight

1. In the Mission Editor, make a new mission on the Caucasus map and put Germany on one side.
2. Add an airplane: country Germany, type **Zeppelin P class**, skill **Player**.
3. First waypoint: **Turning point**, height 500 m, speed 75 km/h. She starts in the air.
4. In the payload tab, take 100 % fuel and the load **L 13, 8 September 1915**.
5. Fly. She starts in balance, and the crew holds height and course for you.

Press `/` at any place on board to see what you can do there. Nothing happens fast on an airship: give her 10 to 20 seconds to answer.

| Keys | What they do |
|---|---|
| `1` to `9`, `0`, `-`, `=` | the twelve stations, from the commander to the hammocks in the hull |
| `Page Up`, `Page Down` | all engines faster, slower |
| `Left Shift` + arrow keys | order another height or course |
| `Right Shift` + `K` | the crew's leaflet on the kneeboard |
| `L` | electric lamps |

## What is on board

| | |
|---|---|
| ![The control car](docs/control-car.jpg) | ![The order board](docs/order-board.jpg) |
| **The control car.** Rudder and elevator wheels you turn by hand, or leave to the crew. | **The order board.** Engines, height, course, water, gas, and gunners in one place. |
| ![The walkway in the hull](docs/walkway.jpg) | ![The gun platform](docs/platform.jpg) |
| **The walkway inside the hull**, with the bombs over their doors. | **The gun platform** on top of the hull. |
| ![The rear engine car](docs/rear-car.jpg) | ![The control car at night](docs/night.jpg) |
| **Three Maybach engines** in the rear car. They can be hit and catch fire, and you can put the fire out. | **At night**, with the electric lamps on. |
| ![The view at the bomb sight](docs/bomb-sight.jpg) | ![The control car after a hard landing](docs/after-a-crash.jpg) |
| **The bomb sight.** Your view is held over it, and the boards stay within reach. | **After a hard landing.** Cars are stove in, propellers splinter, windows crack. |
| ![The chart table](docs/chart-table.jpg) | ![The wireless](docs/wireless.jpg) |
| **The chart table.** Two threads on the bearings of two stations, and a brass ring where you are. | **The wireless.** Tune it, listen, and time the dots. |

The pictures show the mod's own model, rendered outside DCS. The land in the bomb sight is drawn.

## The handbook

![Pages of the handbook](docs/handbook.jpg)

The zip holds a handbook of 62 pages in the style of a service book of 1915: numbered plates of every station, three folding drawings, chapters on flying, bombs, guns, fire and finding your way, and every key.

## Known limits

- She starts in the air only. There is no ground crew yet.
- The spare steering stand in the rear car is only there to look at.
- The 3-inch gun and the searchlight are new and have had few test flights. How dangerous they are is not settled.
- At night the anti-aircraft guns and searchlights hardly find you by themselves. Our night missions have a script that lets their crews hear your engines and fires part of the rounds. In missions of your own they need daylight.
- Once, after changing from the outside view (F2) back to the cockpit (F1), the ship was not visible. If it happens to you, please tell us at which station you were.
- The chart table has real charts for the Normandy and the Caucasus map only.
- Her nose does not crumple in a crash.
- Zeppelins flown by the computer have become calmer, but give them waypoints far apart and 40 knots, and no orbit.
- Nobody has tried her in VR or in multiplayer yet. In multiplayer, everybody would need this same version.

## If something goes wrong

- **She isn't in the list of airplanes:** the folder `ZeppelinP` must not lie inside a second folder `ZeppelinP`.
- **She doesn't fly properly from the first second:** check that `ZeppelinP\bin\ZeppelinP.dll` exists. Some virus scanners lock away files they don't know.
- **Anything else:** open an issue and add these two files, before you start DCS again: `Saved Games\DCS\Logs\dcs.log` and `ZeppelinP\bin\ZeppelinP.log`. The first one can hold your Windows user name, so look through it before you post it.

## What is real and what is a guess

The hull, tail, cars, bow windows, propellers and gun platform are measured on drawings and photographs of 1915. The engines follow a real Maybach of the same type, and the machine guns are the MG 08. The bomb sight, wireless set, chart table, trim board, bomb racks, signs and many small fittings are guesses made with care. How much damage she takes is chosen for play.

## Credits

- Lettering: the Hershey fonts by A. V. Hershey, U.S. National Bureau of Standards
- Coastlines on the chart: [Natural Earth](https://www.naturalearthdata.com) (public domain)
- Photographs behind wood, metal, cloth, leather and paper: [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com), both CC0
- Engine sound: made from scratch for this mod, modeled on the 1914 Benz aircraft engine in [this video by Jay Leno's Garage](https://www.youtube.com/watch?v=sqN0P0iqids). No recording from the video is in the mod, and Jay Leno's Garage has no connection with it.
- Type in the handbook: Old Standard, UnifrakturMaguntia, UnifrakturCook, Special Elite, La Belle Aurore, Libertinus Serif

All sources, and the license terms of the small library parts in the flight model, stand in THIRD-PARTY NOTICES.txt in the download.

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Take it, share it, change it, and build something of your own from it, free of charge. Give credit ("Zeppelin P class for DCS World", with a link to this page), and don't sell it or use it commercially. The whole text is in [LICENSE.txt](LICENSE.txt).

The mod is made for fun. It is not made, approved or supported by Eagle Dynamics. DCS World is their product and trademark.
