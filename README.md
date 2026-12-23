# Singapore Omakase Survival Atlas

Interactive atlas and economics model of Singapore omakase and fine-dining restaurants (23 Dec 2026).

- Main census: 151 venues (111 open / 39 closed / 1 status-conflicting)
- Budget/viral stratum: 45 venues (36 open / 8 closed / 1 unconfirmed), kept separate
- 183 combined unique venues; 13 overlaps flagged, never double-counted
- Michelin-audited: 44/44 starred proper restaurants (hawker stalls and Bib Gourmand excluded)
- Includes geospatial map, survival analysis by area/ownership, P&L breakdown and simulator, ownership concentration, and diner-value tiers

Open `index.html` in a browser, or view via GitHub Pages once enabled.

## Caveats

The census is purposive and visibility-biased, not a complete register: unstarred closures are under-counted, so open:closed ratios overstate true survival. Private restaurant P&Ls are modelled, not disclosed. Coordinates are approximate (~300 m). Prices are listings checked 23 Dec 2026, not live quotes.

## Data

`data/` contains the census CSVs (main, Michelin/gap/social/listicle additions, budget stratum, ownership map).
