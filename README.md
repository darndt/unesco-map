# World Heritage Map

Interactive map of all UNESCO World Heritage Sites (cultural, natural, mixed).

- **Map:** MapLibre GL + [OpenFreeMap](https://openfreemap.org) "Liberty" vector tiles
- **Hosting:** static export on GitHub Pages; Ruby (Sinatra + Puma) for local development, data in SQLite via Sequel
- **Data:** official UNESCO list ([data.unesco.org](https://data.unesco.org/explore/dataset/whc001/)),
  linked to Wikidata (property P757) for Wikipedia articles and Commons images
- **Descriptions:** written fresh for each site by Claude from UNESCO and Wikipedia facts

## Setup

```sh
bundle install                        # Ruby 4.0.9 (see .ruby-version); skips the :import group if configured
bundle exec rake import:data          # UNESCO + Wikidata + Wikipedia (~10 min, Wikipedia is rate-limited)
echo 'ANTHROPIC_API_KEY=sk-ant-...' > .env   # or export it in your shell
BUNDLE_WITH=import bundle install     # the Anthropic SDK is only needed for descriptions
bundle exec rake import:descriptions  # ~1,270 Claude calls, resumable
bundle exec rake stats
bundle exec rackup -p 9393            # http://localhost:9393
```

### Publishing to GitHub Pages

The live site is fully static: `rake export` renders every API response to JSON files in `dist/`,
and `rake deploy` force-pushes that folder to the `gh-pages` branch.

```sh
bundle exec rake export    # writes dist/ (preview: ruby -run -e httpd dist -p 8000)
bundle exec rake deploy    # export + push to origin's gh-pages branch
```

In the GitHub repo, set Settings → Pages to deploy from the `gh-pages` branch, folder `/ (root)`.
The Sinatra server is only for local development. All frontend URLs are relative so the site
works under `/<repo>/`.

Until descriptions are generated, popups show the first two sentences of the Wikipedia intro.

### Description options

| env var            | default            | meaning                                   |
| ------------------ | ------------------ | ----------------------------------------- |
| `LIMIT=20`         | all                | only write N descriptions (try it first)  |
| `FORCE=1`          | off                | regenerate existing descriptions          |
| `DESCRIBE_MODEL`   | `claude-sonnet-5-5`| Claude model                              |
| `DESCRIBE_THREADS` | `4`                | parallel requests                         |

Raw downloads are cached in `data/raw/`; run any import with `REFRESH=1` to re-download.

## Features

- Dots coloured by type (orange cultural, green natural, purple mixed); red ring = List of World Heritage in Danger
- Type filters and an "in danger only" toggle
- Search by site name or country (accent-insensitive, keyboard navigable)
- Popup: image, generated description, links to UNESCO, Wikipedia and Wikidata
- Shareable links: `?site=668` opens Angkor
- Visited sites: mark a site in its details (or press <kbd>V</kbd>); visited dots get a dark ring and a tick, and
  the panel filters All / Visited / Not visited. They are saved in the browser (localStorage), no account needed.
  The link button copies `?visited=…` (a bitset over UNESCO reference numbers, ≤ ~300 characters); opening it
  on another device imports the list, offering to merge or replace when that browser already has some.
