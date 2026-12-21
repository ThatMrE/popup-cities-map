# Pop-up Cities Map

Interactive global map of pop-up cities and Zuzalu-ecosystem villages, 2023–2026.

**Live site:** [https://popupcitiesmap.netlify.app/](https://popupcitiesmap.netlify.app/)

Filter the map by status (live, upcoming, past) and network (Zuzalu, Edge City, The Mu, Vitalia, Zanzalu, ShanHaiWoo, Network School, and others). Search by city, country, or theme, then open a place for dates, a short description, and its website. The base map is Esri's light gray canvas.

## Run locally

From this directory:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080/](http://localhost:8080/).

The page is a single static file (`index.html`) plus icons. No build step.

## Keyboard and motion

- Tab through search, filters, the city list, and the map.
- With the map focused, arrow keys pan and `+` / `−` zoom.
- Escape closes the submit dialog. On a small screen it also closes the city list.
- Animations and map pans respect `prefers-reduced-motion`.

On narrow screens a compact stats strip stays on the map. List, search, and network filters open from **List**.

## Submit a city

**Submit a pop-up city** posts to a Netlify Form named `popup-city-submission`. **Preview on map** drops a local pin first. Preview pins are not saved.

## Data

All cities live in the `EVENTS` array in `index.html`. Sources noted on the page: xyz.city, edgecity.live, zuzalu.city, thouartofficial.com, and the site linked from each pop-up, covering 2023–2026.

## Deploy

[Netlify](https://www.netlify.com/) publishes this repository root. `netlify.toml` sets the publish directory and these response headers:

- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

## License

MIT © 2026 Elliot Roth. See [LICENSE](LICENSE).
