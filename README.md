# Fluent in Football

A second screen for following a football game and learning what to watch. [Open Fluent in Football](https://fluentin.football/).

I love football and wanted to understand it more deeply. This app uses live play reports and historical stats to help you see where to look, who is involved, and what each play changed. It supports college football and the NFL.

**[Try the app](https://fluentin.football/) · [Report an issue](https://github.com/natebking/football-companion/issues) · [MIT license for the app code](LICENSE)**

No account or API key is needed to run the web app. Start with the searchable game list, or choose a finished game and step through its play reports. The app reads reported data; it does not watch the broadcast or identify formations from video.

## What it does

- **Watch live or replay finished games:** Pick any live FBS college or NFL game, or use **Games → Finished games** to step play-by-play through completed games with scores hidden until you reach them.
- **TV sync & field direction:** Hold live updates by 0–90 seconds so the app stays behind your broadcast, and set **Match TV** so the field diagram attacks the same direction as your sideline camera.
- **Watch next & Last play:** Before the snap, highlights a player, drive trend, or down-and-distance decision to watch for; after the play, breaks down what changed (yards after catch, penalties, hurries) with plain-English definitions on tap.
- **Read the game vs. Beginner mode:** Defaults to watching-the-game context; switch to **Beginner** in Settings for rule explanations as plays happen.
- **Past plays, practice & game journal:** Includes 12 worked examples from real NFL/college games (nflverse, FTN Data, CollegeFootballData), 6 practice questions, and a local browser journal with post-game reviews.

For implementation notes and September 2026 evaluation write-ups, see the [recent game audit](docs/RECENT-GAME-AUDIT-2026-09-13.md), [cue-selection audit](docs/CUE-SELECTION-2026-09-13.md), [context results](docs/CONTEXT-RESULTS-2026-09-06.md), [coaching transfer study](docs/COACHING-TRANSFER-RESULTS-2026-09-06.md), [forecast replay](docs/FORECAST-REPLAY-RESULTS-2026-09-06.md), and [practice-export audit](docs/PRACTICE-AUDIT-2026-09-06.md).

## Data and limits

The static app polls ESPN directly in the browser. Historical tendencies ship as JSON; they describe past situations, not the next play's formation or strategy. Richer live details vary by game. Missing routes, coverage, or assignments are not inferred. All explanations are deterministic, with no runtime AI calls or backend.

The NFL tendency table covers 2023–2025. The scheduled September 8 college refresh covers 2023–2026, with a partial 2026 season and 373,073 eligible plays. The NFL refresh adds 104,878 eligible plays, but its chronological test found no reliable forecasting advantage over a situation-only baseline. Treat the percentages as descriptive history. See the [data refresh and source audit](docs/DATA-REFRESH-2026-09-05.md) for results, reproduction commands, and access limits. CFBD live requires a higher subscription tier; Sportradar is not connected. Public FTN charting supplies historical lessons, not live tactical observations.

## License and contributions

Original application code and original documentation are available under the [MIT License](LICENSE). Provider data and source reports, FTN-derived lessons, fonts, and team assets have separate terms described in [NOTICE.md](NOTICE.md). They are not covered by a blanket MIT data license. ESPN access and redistribution rights remain an unresolved provider limitation; source attribution does not grant permission.

Issues and pull requests are welcome. Useful reports include the game or replay URL, the play or clock, what the app showed, and what you expected. Please do not put credentials or private browser exports in a public issue. Changes to analysis should include the supporting data and preserve the separation between reported facts and things to watch for.

## Develop and verify

The live app is in `web/`. The root `index.html` is the frozen broadcast-timing instrument, published at `/stopwatch`.

```sh
git clone https://github.com/natebking/football-companion.git
cd football-companion
node scripts/build-web.mjs
python3 -m http.server 8765 --bind 127.0.0.1 --directory .vercel-build
node --test tests/*.test.js
.venv/bin/python -m unittest discover -s tests -p 'test_*.py'
```

The tests cover curated real ESPN plays, scoring and penalty edge cases, prediction grading, and request races. The interface also needs browser verification against a live game after changes.

To check logo stability, serve the repository root with `python3 -m http.server 8765 --bind 127.0.0.1` and open `/tests/logo-rendering.html`. These browser checks exercise the actual rendering functions through repeated refreshes, score and delay changes, game reordering, and image failures. Logos and focused game buttons must remain in place as their text updates.

- [Live broadcast audit](docs/LIVE-BROADCAST-AUDIT-2026-09-06.md): observed Louisville–Ole Miss misses, better candidate explanations and timing limits; no new app release.
- [Player-focused implementation](docs/PLAYER-FOCUS-2026-09-06.md): selection rules, simplified design, replay examples and verification.
- [Formation-analysis feasibility](docs/FORMATION-ANALYSIS-FEASIBILITY-2026-09-06.md): source limits and a possible visual experiment; visual analysis is deferred.
- [Next live-analysis pass](docs/LIVE-ANALYSIS-NEXT-PASS-2026-09-06.md): original assessment, implemented pieces and remaining prompt-to-result work.
- [Review follow-up](docs/REVIEW-FOLLOWUP-2026-09-06.md): resolved findings, current fixes and remaining research.
- [Data and privacy](web/data.html) and [third-party notices](NOTICE.md): data sources, adaptations and what stays in this browser.
- [Build contract](docs/CONTRACT.md): interfaces, statistical validation, and truth boundaries.
- [Context brief](docs/context-brief.md) and [prompt scaffold](docs/prompt-scaffold.md): original design and future ideas, including up to four feeds.
- [Deployment](docs/DEPLOYMENT.md): Vercel deployment setup and troubleshooting.

```sh
vercel deploy --prod
```

Vercel project: `football-companion`. Git pushes alone do not deploy this project.

## Publish an enriched college review

```sh
.venv/bin/python engine/export_game_review.py --game 401858433 --team Oregon --year 2026 --refresh
# Or find a team's finished game today:
.venv/bin/python engine/export_game_review.py --recent --team Oregon --refresh
```

This uses the existing private CFBD key, caches raw source versions under ignored `data/`, and writes public facts to `web/reviews/`. Publish those files with the app. Other games can still be reviewed against ESPN directly; richer CFBD fields arrive only after the export is refreshed.

Builds produce a SHA-256 manifest for the deployed assets. Each journal entry records its build fingerprint and historical-table period, enabling later analysis of the version actually shown. See [journal implementation and verification](docs/JOURNAL-2026-09-05.md).
