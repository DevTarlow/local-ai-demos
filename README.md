# Local AI Demos

I like running local models through tests on my own setup, which is what a lot of people have too: an RTX 3060 12 GB with 64 GB system RAM on Ubuntu. These demos were built using 1 prompt each and put live at https://mossaistudio.com/lab/#demos. Every demo is a single self-contained `index.html` file, committed as it came out of the run with no cleanup.

Because they came straight from single-prompt runs, expect a few rough edges here and there. The models and cards used are listed below, and I'll keep adding more demos with different models as I test them. This repo has the source if you want to inspect how they work or build on them.

## Screenshots

| Demo | Preview |
| --- | --- |
| [Aether Terrarium](aether-terrarium/index.html) | [![A glass biosphere holding a small island, circled by thin gold orbits.](screenshots/aether-terrarium.png)](aether-terrarium/index.html) |
| [Bioluminescent Lichen](biolumi-lichen/index.html) | [![A glowing lichen branch over dark pond water at night, lit by green spores.](screenshots/biolumi-lichen.png)](biolumi-lichen/index.html) |
| [Frost on Glass](frost-on-glass/index.html) | [![A frosted four-pane window at night with ice dendrites and a warm room glow.](screenshots/frost-on-glass.png)](frost-on-glass/index.html) |
| [Kintsugi Fracture](kintsugi-fracture/index.html) | [![A dark celadon bowl on a lit pedestal, with fine gold seams across the glaze.](screenshots/kintsugi-fracture.png)](kintsugi-fracture/index.html) |
| [NIGHTLINE // 84](nightline-84/index.html) | [![A neon highway at sunset with a small car, a setting sun, and a synthwave skyline.](screenshots/nightline-84.png)](nightline-84/index.html) |

## What is in here

All five demos were made with the same setup:

- Model: `Qwen4-35B-A3B-UD-Q4_K_M`
- Card: RTX 3060 (12 GB)

| Folder | Demo | Notes |
| --- | --- | --- |
| [aether-terrarium](aether-terrarium/index.html) | Aether Terrarium | Suspended glass biosphere in Three.js with mouse wind, cloudbursts, 3 mood presets, camera presets (`1`-`3`), and procedural sound (`S`). |
| [biolumi-lichen](biolumi-lichen/index.html) | Bioluminescent Lichen | Nocturnal kinetic bloom scene in Three.js with interactive water ripples, 3 color themes, camera views (`1`-`3`), and ambient audio (`S`). |
| [frost-on-glass](frost-on-glass/index.html) | Frost on Glass | WebGL2 window and ice dendrite lab with breath, finger, and seed tools, a temperature slider (`-28°C` to `-2°C`), and 3 scene moods. |
| [kintsugi-fracture](kintsugi-fracture/index.html) | Kintsugi Fracture | Three.js ceramic and molten gold lab with 3 vessel shapes, 3 glazes, fracture/mend controls, and seam separation. |
| [nightline-84](nightline-84/index.html) | NIGHTLINE // 84 | Synthwave highway racer in Three.js with near-miss boost combos, 3 cameras (`C` or `1`-`3`), keyboard/touch controls, and audio toggle (`M`). |

The root `index.html` is a launcher that links all five demos with a screenshot for each.

## Requirements

- A browser with WebGL2 enabled.
- Python 3 or Node.js (`npx`) to serve the files over local HTTP.
- An internet connection, since Three.js loads from `unpkg.com`.

## Running locally

The demos use ES module `importmap` tags, so serve the repo over a local HTTP server instead of opening `index.html` straight from `file://`:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/` for the launcher page, or go straight to a demo folder like `http://localhost:8000/aether-terrarium/`.

If you have Node.js instead of Python, `npx serve` works the same way.

## Notes and quirks

- All five demos load Three.js (`0.170.0`) from `unpkg.com`, so they won't run offline unless you vendor it locally.
- Every demo includes an `H` shortcut to hide the HUD if you want a clean view or capture.

## Contributing

Fork these and take them wherever you want. I'm not taking pull requests on this repo.

## License

Released under the [MIT License](LICENSE). Use, edit, and build on any of these however you like.
