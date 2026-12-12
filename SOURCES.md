# Sources, attribution and known gaps

This file records where every fact in this repository comes from,
what each source does and does not cover, and what is knowingly
missing. Nothing here is invented: a time that is not published is
listed as `TBD`. A session that did not happen (cancelled race)
has no line at all.

## License of this compilation

The compilation in this repository (the season files and the
generated JSON) is dedicated to the public domain under
**CC0 1.0 Universal** (see `LICENSE`). Anyone may copy, modify and
use it, including commercially, with no restrictions.

## Primary source: Wikipedia (CC BY-SA 4.0)

Race dates, circuits, results and session times were compiled from
the English Wikipedia, and from nowhere else:

- Season articles (`2005 GP2 Series` … `2016 GP2 Series`,
  `2017 Formula 2 Championship` … `2027 Formula 2 Championship`):
  the calendar table (round, circuit, race dates) and the season
  summary / results table (Feature race winner and team per round).
- Round articles (e.g. `2024 Sakhir Formula 2 round`): the session
  start times stated in the prose ("Qualifying was held on … at
  HH:MM local time (UTC±N)"), converted to UTC. 253 round articles
  were read (every round 2005–2026); 31 of them state session
  times, all in 2024–2026.

Attribution, as required by CC BY-SA 4.0: *"Formula 2 / GP2
Series calendars, results and session times compiled from
Wikipedia (en.wikipedia.org), licensed under CC BY-SA 4.0."* If
you reuse this data, keep that attribution and share adaptations
under the same license for the Wikipedia-derived parts; the CC0
dedication above applies to this compilation as a whole.

The build scripts that fetched and parsed these pages
(`parse_seasons.py`, `times_pass.py`, `generate.py`, plus the
intermediate `seasons_raw.json` / `times.json`) are kept with the
Momentum sync tooling at `~/workspace/sportcal-sync/f2-build/`
for auditability; they are not part of this repository.

## Deliberately NOT used

No FIA / fiaformula2.com page, no Ergast/Jolpica (F1 only), no
Blacktop Data, formulascraper, f2calendar.com or any other
aggregator was used as a source. The FIA site was not even used
for verification of the 2027 calendar: the Wikipedia 2027 season
article already lists the 14 rounds, and the dates agree with the
calendar already carried by Momentum's `gen_motor.py`
(`EXPECTED` table, 14 rounds, 14 Mar – 12 Dec 2027).

## Coverage per era (5 December 2026)

| Era | Rounds | Session times | Notes |
|---|---|---|---|
| GP2 2005–2006 | 12 + 11 | None (all TBD) | Calendar tables have no time columns. Monaco rounds had no Sprint race. |
| GP2 2007–2011 | 11 + 10 + 10 + 10 + 9 | Feature + Sprint races, real UTC times | The season calendar tables carry Local and UTC columns for both races (99 timed races). Practice/Qualifying times are not published there. |
| GP2 2012–2016 | 12 + 11 + 11 + 11 + 11 | None (all TBD) | Calendar tables have no time columns. |
| F2 2017–2023 | 11 + 12 + 12 + 12 + 8 + 14 + 13 | None (all TBD) | Round articles state no session times in this era. |
| F2 2024 | 14 | 8/14 rounds timed (22 session times) | Rounds 7, 10–14 state no times. |
| F2 2025 | 14 | 10/14 rounds timed (29 session times) | Rounds 1–4 state no times. |
| F2 2026 | 14 | 13/14 rounds timed (40 session times) | Yas Island (round 14) states no times yet. |
| F2 2027 | 14 | None yet (all TBD) | Dates only; times not published yet. Never approximated. |

Totals: 267 rounds, 536 races, 1,071 session lines — 190 with a
real time, 881 TBD. Practice sessions are TBD everywhere: no
Practice start time was found in any source used.

## Session-day rules (derived from the dates, not invented)

Practice and Qualifying sit on the day before the first race of
the weekend — except Monaco, where Practice is Thursday and
Qualifying Friday (Feature Friday in the GP2/F2 2017–2020 era,
Sprint Saturday from 2022). Concretely: GP2/F2 2017–2020 rounds
run Practice/Qualifying Friday (Feature Saturday, Sprint Sunday);
2021 rounds run them Friday (two Sprints Saturday, Feature
Sunday; Monaco: Practice Thursday, Qualifying and Sprint 1
Friday); 2022+ rounds run them Friday (Sprint Saturday, Feature
Sunday; Monaco: Practice Thursday, Qualifying Friday); Saturday
race weekends (Bahrain/Jeddah 2024, Baku 2026) run them Thursday.

## Grand Prix names

The Grand Prix name is the Formula 1 Grand Prix the round
supports, taken from the season article's "Supporting" column
where it exists (2005–2017). Where the season article has no
Supporting column (2018–2027), the name is derived from the
circuit (Bahrain International Circuit → Bahrain Grand Prix,
etc.), with year-specific cases: Imola is the San Marino Grand
Prix in 2005–2006 and the Emilia Romagna Grand Prix in
2022–2025; Barcelona-Catalunya is the Spanish Grand Prix except
in 2026, when it is the Barcelona-Catalunya Grand Prix (Madrid
takes the Spanish Grand Prix that year). Stand-alone rounds take
a location name: Valencia 2006–2007 (Ricardo Tormo), Jerez 2017,
Portimão 2009 (Portuguese Grand Prix), Mugello 2020 (Tuscan Grand
Prix). The 2011 non-championship GP2 Final at Yas Marina is not
a championship round and is not listed.

The official name is the plain Grand Prix name in every round:
the season articles carry no title sponsors for these rounds,
and a sponsor is never invented.

## Circuit names: the official name at the time

LOCATION carries the **official name of the circuit/venue at the
time the event takes place**, verified per era from the Wikipedia
season articles (never guessed). Normalisations applied:
"Istanbul Racing Circuit" (2005) → Istanbul Park; "Circuit de
Magny-Cours" → Circuit de Nevers Magny-Cours; "Monza Circuit" /
"Autodromo Nazionale Monza" → Autodromo Nazionale di Monza;
"Imola Circuit" → Autodromo Enzo e Dino Ferrari; "Hockenheimring
Baden-Württemberg" → Hockenheimring; "Circuit de Catalunya" until
2013, "Circuit de Barcelona-Catalunya" from 2014. The city is the
venue's town as given by the season article (e.g. Barcelona in
2022, Montmeló in other years; "Yas Island" normalised to Abu
Dhabi).

## Special cases

- **Spa-Francorchamps 2019 (round 9):** the Feature race was
  abandoned after 2 laps following the fatal accident of
  Anthoine Hubert, and the Sprint race was cancelled. The round
  lists Practice and Qualifying only — no race event.
- **Melbourne 2025 (round 1):** the Feature race was cancelled
  (rain). The round lists Practice, Qualifying and the Sprint
  race — no Feature race event.
- **Sochi 2021 (round 6):** Sprint Race 2 was cancelled (rain).
  The round lists Sprint Race 1 and the Feature race only.
- **Baku 2026 (round 12):** the round was moved forward a day
  (Remembrance Day) and ran a split format — one Sprint race,
  two Feature races and two qualifying sessions (Qualifying 1
  Thu 24 Sep 10:15 UTC, Qualifying 2 Thu 24 Sep 10:30 UTC,
  Sprint Fri 25 Sep 04:15 UTC, Feature Race 1 Fri 25 Sep 10:15
  UTC won by Alex Dunne / Rodin Motorsport, Feature Race 2 Sat
  26 Sep 07:00 UTC won by Rafael Câmara / Invicta Racing). The
  round result is the winner of Feature Race 2.
- **Bahrain/Jeddah 2026:** cancelled (Iran war) and replaced by
  Miami and Montreal; they do not appear in the 2026 season.
- **2021 format:** three races per weekend (two Sprints +
  Feature). Monaco ran Sprint Race 1 on Friday, Sprint Race 2
  and the Feature race on Saturday.
- **Monaco GP2 2005–2007:** single-race rounds (Feature only,
  no Sprint race). From 2008 the Monaco round has both races.
- **2026 Yas Island (round 14):** in progress at the time of
  writing (5 December 2026). Sessions TBD, result pending — to
  be completed when the round article states the results.

## Verification (5 December 2026)

- Round counts per season match the viability study (§4.1):
  12, 11, 11, 10, 10, 10, 9, 12, 11, 11, 11, 11 (GP2),
  11, 12, 12, 12, 8, 14, 13, 14, 14, 14, 14 (F2) = 267.
- 2027 rounds and Feature dates match Momentum's `gen_motor.py`
  `EXPECTED` table exactly (14/14).
- Spot check against the round-article infoboxes (Feature winner
  + Feature date) for 105 rounds across 9 seasons (GP2 2005,
  2010, 2016; F2 2018, 2020, 2021, 2023, 2025, 2026): **0
  discrepancies**. The only round without a match is Yas Island
  2026, not yet run. (Two naming variants were kept in the season
  summary form: "Zhou Guanyu" not "Guanyu Zhou", "Alex Dunne" not
  "Alexander Dunne".)
- Every round-article session time was checked to fall on its
  session's calendar date in UTC (no date shifts).
- `tools/txt2json.py` validates on every run: 267 rounds,
  1,071 sessions, 190 timed.

## Known gaps (do not "fix" by inventing data)

- **Session times 2005–2006 and 2012–2023**: not published in
  the sources used (season tables have no time columns before
  2007 or after 2011; round articles state no times before
  2024). All those sessions are TBD.
- **Practice times**: not found anywhere in the sources used
  (all 267 Practice sessions TBD). Qualifying times exist only
  where a round article states them (2024–2026).
- **2024 rounds 7, 10–14; 2025 rounds 1–4; 2026 Yas Island**:
  the round articles state no session times (yet, for Yas).
- **Sprint race winners**: deliberately not recorded in this
  repository (calendar + Feature results only); they belong to
  the results compiler (Fase C).
- **2026 Yas Island result**: pending (race on 6 December 2026).
- **2027 start times**: not published yet by anyone. They will
  be added here as soon as the timetables are published. Never
  approximated.

## Totals (5 December 2026)

- 23 season files (2005–2027), 267 rounds, 536 races.
- 1,071 session lines: 190 with a real time (99 from the
  2007–2011 calendar tables + 91 from 2024–2026 round articles)
  and 881 TBD.
- 251 Feature race winners recorded (2005–2026, excluding Spa
  2019, Melbourne 2025 and Yas Island 2026, which have none).

## Practice/Qualifying time sources 2024-2026 (per session)

Practice/Qualifying start times are scheduled times from official
timetables/previews (facts compiled under CC0; Marc approved
12 Dec 2026, Belgium-dates model). One citation per session:

| Season | Round | GP | Session | Local | UTC | Source |
|---|---|---|---|---|---|---|
| 2024 | 1 | Bahrain Grand Prix | Practice | 2024-02-29 12:05 +03:00 | 2024-02-29T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Sakhir%20Event%20-%20VISA%20-%20F3%20Sakhir%202024_0.pdf) |
| 2024 | 2 | Saudi Arabian Grand Prix | Practice | 2024-03-07 12:55 +03:00 | 2024-03-07T09:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Jeddah%20Event%20-%20VISA%20-%20F2%20Jeddah%202024.pdf) |
| 2024 | 3 | Australian Grand Prix | Practice | 2024-03-22 10:00 +11:00 | 2024-03-21T23:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Melbourne%20Event%20-%20VISA%20-%20F3%20Melbourne%20Event%202024.pdf) |
| 2024 | 4 | Emilia Romagna Grand Prix | Practice | 2024-05-17 11:05 +02:00 | 2024-05-17T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Imola%20Event%20-%20VISA%20-%20F3%20Imola%202024.pdf) |
| 2024 | 5 | Monaco Grand Prix | Practice | 2024-05-23 15:00 +02:00 | 2024-05-23T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Monaco%20Event%20-%20Monaco%20Timetable%20V3_0.pdf) |
| 2024 | 5 | Monaco Grand Prix | Qualifying | 2024-05-24 15:10 +02:00 | 2024-05-24T13:10:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Monaco%20Event%20-%20Monaco%20Timetable%20V3_0.pdf) |
| 2024 | 6 | Spanish Grand Prix | Practice | 2024-06-21 11:05 +02:00 | 2024-06-21T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Barcelona%20Event%20-%20VISA%20-%20F3%20Barcelona%20Event%202024.pdf) |
| 2024 | 7 | Austrian Grand Prix | Practice | 2024-06-28 10:05 +02:00 | 2024-06-28T08:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Spielberg%20Event%20-%20VISA%20-%20F3%20Spielberg%20Event%202024.pdf) |
| 2024 | 7 | Austrian Grand Prix | Qualifying | 2024-06-28 14:55 +02:00 | 2024-06-28T12:55:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Spielberg%20Event%20-%20VISA%20-%20F3%20Spielberg%20Event%202024.pdf) |
| 2024 | 8 | British Grand Prix | Practice | 2024-07-05 10:00 +01:00 | 2024-07-05T09:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Silverstone%20Event%20-%20VISA%20-%20F3%20Silverstone%202024.pdf) |
| 2024 | 9 | Hungarian Grand Prix | Practice | 2024-07-19 11:05 +02:00 | 2024-07-19T09:05:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Budapest%20Event%20-%20Budapest%20Timetable%20V2.pdf) |
| 2024 | 10 | Belgian Grand Prix | Practice | 2024-07-26 11:00 +02:00 | 2024-07-26T09:00:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Spa%20Francorchamps%20Event%20-%20Spa%20Francorchamps%20Timetable%20V3.pdf) |
| 2024 | 10 | Belgian Grand Prix | Qualifying | 2024-07-26 16:00 +02:00 | 2024-07-26T14:00:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Spa%20Francorchamps%20Event%20-%20Spa%20Francorchamps%20Timetable%20V3.pdf) |
| 2024 | 11 | Italian Grand Prix | Practice | 2024-08-30 11:00 +02:00 | 2024-08-30T09:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Monza%20Event%20-%20VISA%20-%20F3%20Monza%202024.pdf) |
| 2024 | 11 | Italian Grand Prix | Qualifying | 2024-08-30 16:00 +02:00 | 2024-08-30T14:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Monza%20Event%20-%20VISA%20-%20F3%20Monza%202024.pdf) |
| 2024 | 12 | Azerbaijan Grand Prix | Practice | 2024-09-13 11:00 +04:00 | 2024-09-13T07:00:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Baku%20Event%20-%20TIMETABLE%20V3.pdf) |
| 2024 | 12 | Azerbaijan Grand Prix | Qualifying | 2024-09-13 15:00 +04:00 | 2024-09-13T11:00:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Baku%20Event%20-%20TIMETABLE%20V3.pdf) |
| 2024 | 13 | Qatar Grand Prix | Practice | 2024-11-29 14:05 +03:00 | 2024-11-29T11:05:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Doha%20Event%20-%20TIMETABLE%20V3%20-%20updated.pdf) |
| 2024 | 13 | Qatar Grand Prix | Qualifying | 2024-11-29 19:10 +03:00 | 2024-11-29T16:10:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Doha%20Event%20-%20TIMETABLE%20V3%20-%20updated.pdf) |
| 2024 | 14 | Abu Dhabi Grand Prix | Practice | 2024-12-06 11:05 +04:00 | 2024-12-06T07:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Yas%20Marina%20Event%20-%20VISA%20-%20F2%20Yas%20Marina%202024.pdf) |
| 2024 | 14 | Abu Dhabi Grand Prix | Qualifying | 2024-12-06 15:00 +04:00 | 2024-12-06T11:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Yas%20Marina%20Event%20-%20VISA%20-%20F2%20Yas%20Marina%202024.pdf) |
| 2025 | 1 | Australian Grand Prix | Practice | 2025-03-14 10:00 +11:00 | 2025-03-13T23:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_melbourne_event_-_timetable_v3_-_updated_-_melbourne_2025.pdf) |
| 2025 | 1 | Australian Grand Prix | Qualifying | 2025-03-14 17:30 +11:00 | 2025-03-14T06:30:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_melbourne_event_-_timetable_v3_-_updated_-_melbourne_2025.pdf) |
| 2025 | 2 | Bahrain Grand Prix | Practice | 2025-04-11 12:05 +03:00 | 2025-04-11T09:05:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_sakhir_event_-_timetable_v4_-_update_for_friday_night_only_0.pdf) |
| 2025 | 2 | Bahrain Grand Prix | Qualifying | 2025-04-11 16:55 +03:00 | 2025-04-11T13:55:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_sakhir_event_-_timetable_v4_-_update_for_friday_night_only_0.pdf) |
| 2025 | 3 | Saudi Arabian Grand Prix | Practice | 2025-04-18 12:45 +03:00 | 2025-04-18T09:45:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_jeddah_event_-_timetable_v5.pdf) |
| 2025 | 3 | Saudi Arabian Grand Prix | Qualifying | 2025-04-18 18:00 +03:00 | 2025-04-18T15:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_jeddah_event_-_timetable_v5.pdf) |
| 2025 | 4 | Emilia Romagna Grand Prix | Practice | 2025-05-16 11:05 +02:00 | 2025-05-16T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_imola_event_-_visa_-_f3_imola_event_2025.pdf) |
| 2025 | 4 | Emilia Romagna Grand Prix | Qualifying | 2025-05-16 16:00 +02:00 | 2025-05-16T14:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_imola_event_-_visa_-_f3_imola_event_2025.pdf) |
| 2025 | 5 | Monaco Grand Prix | Practice | 2025-05-22 15:00 +02:00 | 2025-05-22T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_monaco_event_-_timetable_v3_-_monaco_2025_0.pdf) |
| 2025 | 5 | Monaco Grand Prix | Qualifying | 2025-05-23 15:10 +02:00 | 2025-05-23T13:10:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_monaco_event_-_timetable_v3_-_monaco_2025_0.pdf) |
| 2025 | 6 | Spanish Grand Prix | Practice | 2025-05-30 11:05 +02:00 | 2025-05-30T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_barcelona_event_-_visa_-_f3_barcelona_event_2025.pdf) |
| 2025 | 7 | Austrian Grand Prix | Practice | 2025-06-27 11:05 +02:00 | 2025-06-27T09:05:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_spielberg_event_-_timetable_v3_0.pdf) |
| 2025 | 8 | British Grand Prix | Practice | 2025-07-04 10:00 +01:00 | 2025-07-04T09:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_silverstone_event_-_timetable_v4_-_silverstone_2025.pdf) |
| 2025 | 9 | Belgian Grand Prix | Practice | 2025-07-25 10:10 +02:00 | 2025-07-25T08:10:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_spa_francorchamps_event_-_timetable_v5_-_spa_francorchamps_2025.pdf) |
| 2025 | 10 | Hungarian Grand Prix | Practice | 2025-08-01 11:05 +02:00 | 2025-08-01T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_budapest_event_-_visa_-_f3_budapest_2025.pdf) |
| 2025 | 11 | Italian Grand Prix | Practice | 2025-09-05 11:00 +02:00 | 2025-09-05T09:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_monza_event_-_timetable_v2_-_monza_2025.pdf) |
| 2025 | 12 | Azerbaijan Grand Prix | Practice | 2025-09-19 10:00 +04:00 | 2025-09-19T06:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_baku_event_-_timetable_v4_-_baku.pdf) |
| 2025 | 13 | Qatar Grand Prix | Practice | 2025-11-28 14:05 +03:00 | 2025-11-28T11:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_lusail_event_-_visa_-_f2_qatar_2025.pdf) |
| 2025 | 14 | Abu Dhabi Grand Prix | Practice | 2025-12-05 11:05 +04:00 | 2025-12-05T07:05:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_yas_marina_event_-_timetable_v4.pdf) |
| 2026 | 1 | Australian Grand Prix | Practice | 2026-03-06 10:00 +11:00 | 2026-03-05T23:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_melbourne_event_-_timetable_v3_-_melbourne_2026.pdf) |
| 2026 | 2 | Miami Grand Prix | Practice | 2026-05-01 09:30 -04:00 | 2026-05-01T13:30:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_miami_event_-_visa_-_f2_miami_2026.pdf) |
| 2026 | 3 | Canadian Grand Prix | Practice | 2026-05-22 10:05 -04:00 | 2026-05-22T14:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_montreal_event_-_visa_-_f2_montreal_2026.pdf) |
| 2026 | 4 | Monaco Grand Prix | Practice | 2026-06-04 15:00 +02:00 | 2026-06-04T13:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_monaco_event_-_timetable_v3_-_monaco_2026.pdf) |
| 2026 | 4 | Monaco Grand Prix | Qualifying | 2026-06-05 15:10 +02:00 | 2026-06-05T13:10:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_monaco_event_-_timetable_v3_-_monaco_2026.pdf) |
| 2026 | 5 | Barcelona-Catalunya Grand Prix | Practice | 2026-06-12 11:05 +02:00 | 2026-06-12T09:05:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_barcelona_event_-_timetable_v4_-_barcelona_2026.pdf) |
| 2026 | 6 | Austrian Grand Prix | Practice | 2026-06-26 11:05 +02:00 | 2026-06-26T09:05:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_spielberg_event_-_timetable_v4_-_spielberg_2026.pdf) |
| 2026 | 7 | British Grand Prix | Practice | 2026-07-03 10:00 +01:00 | 2026-07-03T09:00:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2026_silverstone_event_-_timetable_v5_-_silverstone_2026.pdf) |
| 2026 | 8 | Belgian Grand Prix | Practice | 2026-07-17 11:05 +02:00 | 2026-07-17T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_spa_francorchamps_event_-_visa_-_f3_spa_francorchamps_2026.pdf) |
| 2026 | 9 | Hungarian Grand Prix | Practice | 2026-07-24 11:05 +02:00 | 2026-07-24T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_budapest_event_-_visa_-_f3_budapest_2026.pdf) |
| 2026 | 10 | Italian Grand Prix | Practice | 2026-09-04 10:00 +02:00 | 2026-09-04T08:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/documents/doc_1_-_2026_monza_event_-_f3_visa_-_monza_2026.pdf) |
| 2026 | 11 | Spanish Grand Prix | Practice | 2026-09-11 11:05 +02:00 | 2026-09-11T09:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_madrid_event_-_visa_-_f3_madrid_2026.pdf) |
| 2026 | 12 | Azerbaijan Grand Prix | Practice | 2026-09-24 10:00 +04:00 | 2026-09-24T06:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_baku_event_-_f2_visa_-_baku_2026_-_v2.pdf) |
| 2026 | 13 | Qatar Grand Prix | Practice | 2026-11-27 14:00 +03:00 | 2026-11-27T11:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_lusail_event_-_visa_-_f2_lusail_2026.pdf) |
| 2026 | 14 | Abu Dhabi Grand Prix | Practice | 2026-12-04 11:05 +04:00 | 2026-12-04T07:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_yas_marina_event_-_f2_visa_-_yas_marina_2026.pdf) |
| 2026 | 14 | Abu Dhabi Grand Prix | Qualifying | 2026-12-04 15:00 +04:00 | 2026-12-04T11:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_yas_marina_event_-_f2_visa_-_yas_marina_2026.pdf) |

## Sprint/Feature time sources 2024-2026 (per session)

| Season | Round | GP | Session | Local | UTC | Source |
|---|---|---|---|---|---|---|
| 2024 | 2 | Saudi Arabian Grand Prix | Sprint | 2024-03-08 18:10 +03:00 | 2024-03-08T15:10:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Jeddah%20Event%20-%20VISA%20-%20F2%20Jeddah%202024.pdf) |
| 2024 | 7 | Austrian Grand Prix | Feature Race | 2024-06-30 10:00 +02:00 | 2024-06-30T08:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Spielberg%20Event%20-%20VISA%20-%20F3%20Spielberg%20Event%202024.pdf) |
| 2024 | 7 | Austrian Grand Prix | Sprint | 2024-06-29 13:30 +02:00 | 2024-06-29T11:30:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Spielberg%20Event%20-%20VISA%20-%20F3%20Spielberg%20Event%202024.pdf) |
| 2024 | 10 | Belgian Grand Prix | Feature Race | 2024-07-28 10:00 +02:00 | 2024-07-28T08:00:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Spa%20Francorchamps%20Event%20-%20Spa%20Francorchamps%20Timetable%20V5.pdf) |
| 2024 | 10 | Belgian Grand Prix | Sprint | 2024-07-27 18:15 +02:00 | 2024-07-27T16:15:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Spa%20Francorchamps%20Event%20-%20Spa%20Francorchamps%20Timetable%20V5.pdf) |
| 2024 | 11 | Italian Grand Prix | Feature Race | 2024-09-01 10:05 +02:00 | 2024-09-01T08:05:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Monza%20Event%20-%20VISA%20-%20F3%20Monza%202024.pdf) |
| 2024 | 11 | Italian Grand Prix | Sprint | 2024-08-31 14:15 +02:00 | 2024-08-31T12:15:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Monza%20Event%20-%20VISA%20-%20F3%20Monza%202024.pdf) |
| 2024 | 12 | Azerbaijan Grand Prix | Feature Race | 2024-09-15 11:35 +04:00 | 2024-09-15T07:35:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Baku%20Event%20-%20TIMETABLE%20V3.pdf) |
| 2024 | 12 | Azerbaijan Grand Prix | Sprint | 2024-09-14 14:15 +04:00 | 2024-09-14T10:15:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Baku%20Event%20-%20TIMETABLE%20V3.pdf) |
| 2024 | 13 | Qatar Grand Prix | Feature Race | 2024-12-01 15:20 +03:00 | 2024-12-01T12:20:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Doha%20Event%20-%20TIMETABLE%20V3%20-%20updated.pdf) |
| 2024 | 13 | Qatar Grand Prix | Sprint | 2024-11-30 19:20 +03:00 | 2024-11-30T16:20:00Z | [fia_timetable_pdf](https://www.fia.com/sites/default/files/decision-document/2024%20Doha%20Event%20-%20TIMETABLE%20V3%20-%20updated.pdf) |
| 2024 | 14 | Abu Dhabi Grand Prix | Feature Race | 2024-12-08 13:25 +04:00 | 2024-12-08T09:25:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Yas%20Marina%20Event%20-%20VISA%20-%20F2%20Yas%20Marina%202024.pdf) |
| 2024 | 14 | Abu Dhabi Grand Prix | Sprint | 2024-12-07 16:15 +04:00 | 2024-12-07T12:15:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/sites/default/files/decision-document/2024%20Yas%20Marina%20Event%20-%20VISA%20-%20F2%20Yas%20Marina%202024.pdf) |
| 2025 | 1 | Australian Grand Prix | Sprint | 2025-03-15 14:15 +11:00 | 2025-03-15T03:15:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_melbourne_event_-_timetable_v5_-_updated.pdf) |
| 2025 | 2 | Bahrain Grand Prix | Feature Race | 2025-04-13 14:25 +03:00 | 2025-04-13T11:25:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_sakhir_event_-_timetable_v4_-_update_for_friday_night_only_0.pdf) |
| 2025 | 2 | Bahrain Grand Prix | Sprint | 2025-04-12 17:15 +03:00 | 2025-04-12T14:15:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_sakhir_event_-_timetable_v4_-_update_for_friday_night_only_0.pdf) |
| 2025 | 3 | Saudi Arabian Grand Prix | Feature Race | 2025-04-20 16:25 +03:00 | 2025-04-20T13:25:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_jeddah_event_-_timetable_v5.pdf) |
| 2025 | 3 | Saudi Arabian Grand Prix | Sprint | 2025-04-19 18:15 +03:00 | 2025-04-19T15:15:00Z | [fia_timetable_pdf](https://www.fia.com/system/files/decision-document/2025_jeddah_event_-_timetable_v5.pdf) |
| 2025 | 4 | Emilia Romagna Grand Prix | Feature Race | 2025-05-18 10:00 +02:00 | 2025-05-18T08:00:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_imola_event_-_visa_-_f3_imola_event_2025.pdf) |
| 2025 | 4 | Emilia Romagna Grand Prix | Sprint | 2025-05-17 14:15 +02:00 | 2025-05-17T12:15:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2025_imola_event_-_visa_-_f3_imola_event_2025.pdf) |
| 2026 | 14 | Abu Dhabi Grand Prix | Feature Race | 2026-12-06 13:15 +04:00 | 2026-12-06T09:15:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_yas_marina_event_-_f2_visa_-_yas_marina_2026.pdf) |
| 2026 | 14 | Abu Dhabi Grand Prix | Sprint | 2026-12-05 16:15 +04:00 | 2026-12-05T12:15:00Z | [fia_visa_pdf_with_timetable](https://www.fia.com/system/files/decision-document/2026_yas_marina_event_-_f2_visa_-_yas_marina_2026.pdf) |
