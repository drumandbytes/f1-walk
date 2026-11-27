# F1 Circuit Walks

Free, fan-made walking guides to real F1 street circuits: Monaco, Baku, Singapore, Las Vegas and Melbourne.

**Live:** [f1walk.drumandbytes.dev](https://f1walk.drumandbytes.dev/?ref=f1walk-readme) · [More Drumandbytes projects](https://drumandbytes.com/projects/?ref=f1walk-readme)

A progressive web app that walks you around a circuit corner by corner. Each corner has the apex speed, gear and distance into the lap, a description of the racing line, and history: crashes, lore, who won there. With GPS on, the app advances to the next corner as you approach. A landing page lets you pick a circuit from a world map.

<p>
  <img src="docs/hub.jpg" alt="Landing page: circuit picker with the Monaco layout on a map, plus Baku and Las Vegas walk cards" width="300">
  <img src="docs/monaco.jpg" alt="Monaco walk at stop 2 of 20, Sainte Dévote: apex 210 km/h, gear 5, the chapel fact, and the racing line on the map" width="300">
</p>

## Features

- GPS auto-advance once you're in range of the next corner, with a guard for corners that sit close together. The Auto button turns it off.
- Corner markers turn orange as you approach.
- Works offline after the first load: the app shell, visited map tiles, and an explicit "download map for offline use" button.
- Visited corners and best lap time are saved on your device (no account) and shown on the circuit page and the hub cards.
- The screen stays awake while GPS is active. Fullscreen works on Android and desktop, not iOS.
- No cookies and no personal data. GPS never leaves the device; the only analytics are aggregate page views from Cloudflare Web Analytics.

Install it from Safari (iOS: Share → Add to Home Screen) or Chrome/Brave (Android: install prompt or menu).

GPS uses the browser Geolocation API. Every few seconds it measures the Haversine distance to the next corner and advances once you're close and past the previous one. Battery impact is about the same as keeping Maps open.

## Layout

`build.js` (plain Node, no dependencies) renders `templates/` plus `circuits/<slug>/` into `dist/`: one flat `dist/<slug>.html` per circuit, plus `dist/index.html` for the hub. `dist/` is not committed.

| Path | What it is |
| --- | --- |
| `templates/circuit.html`, `templates/hub.html` | Shared page templates |
| `circuits/<slug>/data.js` | Racing line, corners and facts |
| `circuits/<slug>/meta.json` | Titles, descriptions, per-circuit copy |
| `circuits/<slug>/seo.html` | Hidden crawlable content block |
| `sw.js`, `manifest.json` | Service worker (app shell, OSM tiles) and PWA manifest |
| `tools/align.html` | Dev-only tool for aligning the racing line and corners against real GPS data |

To preview a change, run `node build.js` and open the file in `dist/`. `just build`, `just test` and `just deploy` wrap the common commands.

## Adding a circuit

1. Create `circuits/<slug>/` with `data.js`, `meta.json` and `seo.html`, copying an existing circuit.
2. Use `tools/align.html` to align the racing line and corner positions against map data.
3. Run `node build.js`. The hub picks up the new circuit automatically.

## Deployment

Pushes to `main` build and publish `dist/` to Cloudflare Pages through GitHub Actions. The workflow needs two secrets: `CLOUDFLARE_PAGES_API_TOKEN` (the org-level `dnb-ci-pages-deploy` token, managed in `dnb-cloudflare-tf/tokens.tf`) and `CLOUDFLARE_ACCOUNT_ID`. To deploy by hand:

```bash
node build.js && npx wrangler pages deploy dist --project-name monaco-f1-walk
```

## Data and attribution

Racing line GPS from [bacinger/f1-circuits](https://github.com/bacinger/f1-circuits) (MIT, OpenStreetMap source). Map tiles © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The historical facts are original writing.

Found a corner that's off or a wrong fact? [Open an issue](https://github.com/drumandbytes/f1-walk/issues).

Unofficial fan project, not affiliated with Formula One Licensing B.V., the Fédération Internationale de l'Automobile, or any circuit's organising body. "Formula 1", "F1" and related marks are trademarks of Formula One Licensing B.V.

## How it was made

Built with the help of an AI coding assistant (Claude). I review and test what gets published.

## License

MIT, see [LICENSE](LICENSE). Third-party attributions and the fan-project disclaimer are in [NOTICE](NOTICE).

Made by [Maris](https://drumandbytes.com/?ref=f1walk-readme) · [Buy me a coffee](https://buymeacoffee.com/justmaris)
