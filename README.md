# Zeppelin P class for DCS World

*The German Navy's L 13 of 1915, to fly yourself.*

![L 13 under way](docs/ship.jpg)

A free, fan-made mod for [DCS World](https://www.digitalcombatsimulator.com): 536 feet of airship with twelve crew stations, controls you can click, bombs, seven machine guns, and a crew that answers your orders. You can command her from the order board, or take the wheel yourself.

**[Download the newest version](../../releases)** (one zip, about 400 MB)

Version 0.12.0 is a test version, tried with DCS 2.9.34.31370. It needs no other module.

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

The pictures show the mod's own model, rendered outside DCS.

## The handbook

![Pages of the handbook](docs/handbook.jpg)

The zip holds a handbook of 52 pages in the style of a service book of 1915: numbered plates of every station, three folding drawings, chapters on flying, bombs, guns and fire, and every key.

## Known limits

- She starts in the air only. There is no ground crew yet.
- With a head tracker (TrackIR, opentrack), close it before you use the bomb sight or aim a machine gun.
- The wireless, the chart table and the spare steering stand are only there to look at.
- Damage, crashes and landings are new. A hard knock on the control car shows no damage yet.
- Nobody has tried her in VR or in multiplayer yet. In multiplayer, everybody would need this same version.

## If something goes wrong

- **She isn't in the list of airplanes:** the folder `ZeppelinP` must not lie inside a second folder `ZeppelinP`.
- **She doesn't fly properly from the first second:** check that `ZeppelinP\bin\ZeppelinP.dll` exists. Some virus scanners lock away files they don't know.
- **Anything else:** open an issue and add these two files, before you start DCS again: `Saved Games\DCS\Logs\dcs.log` and `ZeppelinP\bin\ZeppelinP.log`. The first one can hold your Windows user name, so look through it before you post it.

## What is real and what is a guess

The hull, tail, cars, bow windows, propellers and gun platform are measured on drawings and photographs of 1915. The engines follow a real Maybach of the same type, and the machine guns are the MG 08. The bomb sight, wireless set, bomb racks, signs and many small fittings are guesses made with care. How much damage she takes is chosen for play.

## Credits

- Lettering: the Hershey fonts by A. V. Hershey, U.S. National Bureau of Standards
- Coastlines on the chart: [Natural Earth](https://www.naturalearthdata.com) (public domain)
- Photographs behind wood, metal, cloth, leather and paper: [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com), both CC0
- Type in the handbook: Old Standard, UnifrakturMaguntia, UnifrakturCook, Special Elite, La Belle Aurore

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Take it, share it, change it, and build something of your own from it, free of charge. Give credit ("Zeppelin P class for DCS World", with a link to this page), and don't sell it or use it commercially. The whole text is in [LICENSE.txt](LICENSE.txt).

The mod is made for fun. It is not made, approved or supported by Eagle Dynamics. DCS World is their product and trademark.
