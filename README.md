# Formula 2 — open data

Grand Prix calendars, results and session times for the FIA Formula
2 Championship (and its predecessor, the GP2 Series), **2005 to
the present**, in plain text and JSON. Public domain (**CC0 1.0
Universal**): use it as you please, with no restrictions
whatsoever — including commercial use.

This repository is part of [Open Sports Data](https://github.com/open-sports-data),
an open home for sports calendars. It powers the
[Momentum](https://sportcal.github.io/) sports-calendar app, which
adds the value on top: the day and the time in your calendar, team
calendars, history and subscriptions. The data is the raw material;
the product is what is built on it.

GP2 and Formula 2 are **one competition** (the series was renamed
for 2017; same cars, same ladder, same history), so all 23 seasons
live in this single repository, with per-season round numbering.

## Contents

- `seasons/<year>.txt` — one plain-text file per season, the source
  of truth. Human-readable, one round block per Grand Prix.
- `json/<year>.json` — the same data as JSON, generated daily by a
  GitHub Action from the text files. **Do not edit the JSON by hand.**
- `tools/txt2json.py` — the converter (Python, standard library only).
- `SOURCES.md` — where every fact comes from, per era, and the known
  gaps. `LICENSE` — the CC0 dedication.

## The text format

```text
Round 1 | Bahrain Grand Prix | Bahrain International Circuit | Sakhir | Sprint: yes
        | Country: BH | Official: Bahrain Grand Prix
2027-03-12 TBD | Practice
2027-03-12 TBD | Qualifying
2027-03-13 TBD | Sprint Race
2027-03-14 TBD | Feature Race

Round 1 | Bahrain Grand Prix | Bahrain International Circuit | Sakhir | Sprint: yes
        | Country: BH | Official: Bahrain Grand Prix
2024-02-29 TBD | Practice
2024-02-29 13:55 UTC | Qualifying
2024-03-01 14:15 UTC | Sprint Race
2024-03-02 10:30 UTC | Feature Race | Winner: Zane Maloney | Team: Rodin Motorsport

Round 1 | San Marino Grand Prix | Autodromo Enzo e Dino Ferrari | Imola | Sprint: yes
        | Country: IT | Official: San Marino Grand Prix
2005-04-22 TBD | Practice
2005-04-22 TBD | Qualifying
2005-04-23 TBD | Feature Race | Winner: Heikki Kovalainen | Team: Arden International
2005-04-24 TBD | Sprint Race
```

- One `Round` header per Grand Prix, then one line per session.
  The header carries the country of the Grand Prix (ISO alpha-2)
  and the official event name. The Grand Prix name is the name of
  the Formula 1 Grand Prix the round supports (e.g. the Imola
  round is the San Marino Grand Prix); no sponsor is ever invented,
  so the official name here is the plain Grand Prix name.
- The circuit is the **official name of the circuit at the time
  the race takes place**; the city is the venue's town, not an
  address.
- Sessions: Practice, Qualifying, Sprint Race, Feature Race.
  The Feature Race is the main race and carries the result
  (`Winner: … | Team: …`). Sprint winners are not recorded here —
  they belong to the results compiler, not the calendar.
- Weekend shape by era:
  - **GP2 2005–2016 and F2 2017–2020:** Feature race Saturday,
    Sprint race Sunday (Monaco: Feature Friday, Sprint Saturday;
    Monaco GP2 rounds had no Sprint race at all in 2005–2007).
    Practice and Qualifying on Friday (Monaco: Practice Thursday,
    Qualifying Friday).
  - **F2 2021:** three races per weekend — Sprint Race 1 and
    Sprint Race 2 on Saturday, Feature Race on Sunday. Monaco ran
    Sprint Race 1 on Friday, Sprint Race 2 and the Feature race on
    Saturday. Sochi Sprint Race 2 was cancelled.
  - **F2 2022–:** Sprint race Saturday, Feature race Sunday.
    Practice and Qualifying on Friday (Monaco: Practice Thursday,
    Qualifying Friday).
- All times are **UTC**. A session whose time is not published
  (or not found in the sources) is listed as `TBD` — a time is
  never invented or approximated.
- Finished Feature races carry the result on the Feature Race
  line (`Winner: … | Team: …`). A round whose Feature race was
  cancelled or abandoned has **no** Feature Race line (Spa 2019,
  Melbourne 2025); a cancelled Sprint race likewise has no line
  (Sochi 2021 Sprint Race 2).

## The JSON

One file per season, e.g.
`https://raw.githubusercontent.com/open-sports-data/formula2/main/json/2027.json`:

```json
{
  "competition": "Formula 2",
  "season": 2027,
  "license": "CC0-1.0",
  "rounds": [
    {
      "round": 1,
      "grand_prix": "Bahrain Grand Prix",
      "circuit": "Bahrain International Circuit",
      "location": "Sakhir",
      "country": "BH",
      "official_name": "Bahrain Grand Prix",
      "sprint": true,
      "sessions": [
        {"session": "P", "display": "Practice",
         "date": "2027-03-12", "time": null},
        {"session": "RACE", "display": "Feature Race",
         "date": "2027-03-14", "time": null}
      ],
      "result": null
    }
  ]
}
```

Session kinds: `P` (Practice), `Q` (Qualifying), `Q1`/`Q2`
(Baku 2026), `SPRINT`, `SPRINT1`/`SPRINT2` (2021),
`RACE` (Feature Race), `FEATURE1`/`FEATURE2` (Baku 2026).
A split Feature race (Baku 2026) carries its winner on the
session itself; the round `result` is the winner of the last
Feature race run.

## Coverage

| Era | Rounds | Races | Session times |
|---|---|---|---|
| GP2 2005–2006 | 12 + 11 | 23 + 21 | None published (all TBD) |
| GP2 2007–2011 | 11 + 10 + 10 + 10 + 9 | 21 + 20 + 20 + 20 + 18 | Feature + Sprint races, real UTC times from the season calendar tables |
| GP2 2012–2016 | 12 + 11 + 11 + 11 + 11 | 24 + 22 + 22 + 22 + 22 | None published (all TBD) |
| F2 2017–2023 | 11 + 12 + 12 + 12 + 8 + 14 + 13 | 22 + 24 + 22 + 24 + 23 + 28 + 26 | None published (all TBD) |
| F2 2024–2026 | 14 + 14 + 14 | 28 + 27 + 29 | Real times where stated in the round articles (91 session times); the rest TBD |
| F2 2027 | 14 | 28 | Dates only — times TBD |

Totals: **267 rounds, 536 races** (the viability study's naive
542 counts every round as two races; the real total is lower:
Monaco GP2 2005–2007 had no Sprint race, Spa 2019 ran neither
race, Melbourne 2025 ran no Feature race, Sochi 2021 ran no
second Sprint race, and Baku 2026 ran an extra Feature race).

See `SOURCES.md` for the full per-era coverage and the list of
known gaps.

## Sources and license

The data in this repository is dedicated to the public domain
(CC0 1.0). Race dates, circuits, results and session times were
compiled from Wikipedia season and round articles (**CC BY-SA
4.0**, attributed in `SOURCES.md`). No other source was used.
See `SOURCES.md` for the full attribution and for what each
source does and does not cover.

## Contributing

- To fix or add data, edit the `seasons/<year>.txt` file and open a
  pull request. Every fact needs a public source (Wikipedia
  article): state it in the pull request.
- Never edit the `json/` files: they are regenerated daily.
- Never invent a time. If a session time is not published, list
  the session as `TBD`.
