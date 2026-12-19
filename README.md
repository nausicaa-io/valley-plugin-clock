<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Clock</h1>

<p align="center">
  Keep the time in other cities, your alarms, several timers, a stopwatch and Pomodoro sessions in one panel beside your notes, and put clocks and countdowns into a note.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-plugin-4163e4" alt="Valley plugin"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-plugin-clock%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-plugin-clock?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A plugin for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/world.png">
  <img src="gallery/light/world.png" alt="The Clock panel beside a meeting note: an analog face and the time in six cities with the day and the offset">
</picture>

## Every city at a glance

The **Clock** tab shows an analog face and, below it, the cities you work with. Each city shows its time, whether it is **Today**, **Tomorrow** or **Yesterday** there, and its offset from you. Add one with **Search cities…** and drag the list into the order you want.

## Timers and focus sessions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/timers.png">
  <img src="gallery/light/timers.png" alt="Three named timers in the Clock panel, two running and one paused, below the preset buttons">
</picture>

Run as many timers as you need and give each one a name. Start a common length from a preset button, or type any duration up to 999 hours. A finished timer rings with **Stop** and **Snooze**, also when every window is closed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/pomodoro.png">
  <img src="gallery/light/pomodoro.png" alt="A running Pomodoro focus session, session 3 of 4 of the Writing profile, beside a draft">
</picture>

The **Pomodoro** tab counts down your focus sessions and breaks and moves on to the next phase by itself. Keep several profiles with their own lengths, such as a short one for email and a long one for writing, and switch between them with **Choose Pomodoro**.

## Alarms that repeat

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/alarms.png">
  <img src="gallery/light/alarms.png" alt="Four alarms with their repeat days, one switched off, beside the studio's weekly routines">
</picture>

Set alarms for **Once**, **Every day**, **Weekdays**, **Weekends** or the days you pick, each with a name and a sound. Switch one off without deleting it. Ringing alarms offer **Snooze**, 9 minutes by default.

## Clocks in your notes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/codeblock.png">
  <img src="gallery/light/codeblock.png" alt="Clock code blocks in a note: a countdown to the launch, a timer button and a world clock">
</picture>

A `clock` code block puts a live countdown, a **Start timer** button, a world clock list or an analog face into any note. The countdown shows **Reached** once the moment has passed.

## How it fits

- **Your data stays in your realm.** Settings, alarms, timers, the stopwatch and Pomodoro are saved in `.valley/plugins/data/clock/`. Clock makes no network requests.
- **Your own sounds.** Audio files you put in `.valley/assets/sounds/alarm-sound/` appear in the sound list next to the five built-in tones.
- **Workflow.** The Workflow plugin can start, pause, resume or cancel timers, create or switch alarms, and react when a timer finishes or an alarm rings.
- **Stopwatch.** Time laps on an analog chronograph or a digital readout.

## Settings

Settings → Clock:

| Setting | What it does | Default |
| --- | --- | --- |
| **Show World clock**, **Show Alarm**, **Show Stopwatch**, **Show Timer**, **Show Pomodoro** | Shows or hides that part of the panel and its settings section. | On |
| **Show second hand** | Sweeps a second hand across the analog clock face. | On |
| **Stopwatch display** | **Analog** chronograph or **Digital** readout. | **Analog** |
| **Alarm sound** | Default sound for new alarms. | **Beep** |
| **Snooze length (minutes)** | How long **Snooze** postpones a ringing alarm or timer. | 9 |
| **Presets** | The timer preset buttons, each an `hr : min : sec` duration with an optional name. Paste a duration such as `1h30min3s`. | 1m, 3m, 5m, 10m, 25m |
| **Pomodoro focus length (minutes)**, **Pomodoro short break (minutes)**, **Pomodoro long break (minutes)**, **Focus sessions before a long break** | The lengths of one Pomodoro profile; **Add Pomodoro** adds another profile. | 25, 5, 15, 4 |

## Commands

Clock's commands run from the Valley CLI; those that need no input also run from the command palette and the menu bar under **Plugins → Clock**. None has a default shortcut.

| Command | What it does |
| --- | --- |
| **Clock: Start a timer** | Starts a timer with a duration and an optional label. |
| **Clock: Pause a timer**, **Clock: Resume a timer**, **Clock: Cancel a timer** | Pauses, resumes or removes a timer. |
| **Clock: Add an alarm** | Adds an alarm at a time, with repeat days and a sound. |
| **Clock: Toggle an alarm** | Switches an alarm on or off. |
| **Clock: Add a world city** | Adds a city to the world clock. |
| **Clock: Start stopwatch**, **Clock: Lap stopwatch**, **Clock: Reset stopwatch** | Controls the stopwatch. |
| **Clock: Start Pomodoro**, **Clock: Pause Pomodoro**, **Clock: Skip Pomodoro phase** | Controls the current Pomodoro session. |
| **Clock: Switch tab** | Opens a tab of the Clock panel. |

## Clock in a note

````markdown
```clock
countdown: 2027-03-01 09:00
label: Spring launch
```
````

A `clock` block takes `countdown`, `timer` (such as `25m`), `world` (a list of cities) or `city` for one analog face; Settings → Markdown → Code blocks lists ready examples.

## Troubleshooting

- **A block shows "Unknown city or time zone".** Use a city from Clock's city search or an IANA zone such as `Europe/Zurich`.
- **A block shows "Not a duration" or "Not a date".** Write durations as `25m`, `1h30m` or `0:45`, and dates as `YYYY-MM-DD` or `YYYY-MM-DD HH:mm`.
- **The timer button reads "Timers are switched off in Clock settings."** Turn **Show Timer** back on under Settings → Clock.

---

## About this repository

Clock with world times, alarms, stopwatch, multiple timers and Pomodoro in the right sidebar.

This repository owns the plugin’s interface, behavior, dependencies, schemas, tests, translations, and compiled releases. It uses Valley manifest API 5 and the injected SDK 8.7 (vendored `@valley/plugin-sdk` 8.7.1, `@valley/plugin-tools` 6.1.0).

Clock installs as an independent plugin. It uses the shared sandbox, permissions, and SDK/IPC contract. Saved data stays in `.valley/plugins/data/clock/`, separate from the replaceable plugin package: settings in `config.json`, ordered alarm and timer records in `alarms.jsonl` and `timers.jsonl`, and session snapshots in `stopwatch.json` (including laps) and `pomodoro.json`. Writes atomically replace each file through the injected file API; Clock does not declare or use SQL datasets.

Alarm audio lives in `.valley/assets/sounds/alarm-sound/`. Clock seeds five WAV tones without overwriting existing files. Add WAV, MP3, M4A, AAC, OGG, Opus, FLAC, or WebM audio files to this folder; the sound selectors refresh automatically while open. Playback depends on the audio codecs supported by Valley. Timer settings show one `hr : min : sec` control per preset, with an optional name beside each duration and a matching-width `+` button to add another row. Hours are limited to 999; named presets carry their name into timers started from the sidebar. Edit the digits or paste a duration such as `1h30min3s`. Changes save when leaving the row or pressing Enter; invalid or duplicate durations keep the saved presets unchanged.

## Installation

Clock is installed from its GitHub repository. In Valley, open Settings → **Plugins** → **GitHub**, choose **Add plugin**, paste `https://github.com/nausicaa-io/valley-plugin-clock` into **Repository URL** and choose **Check repository**. Pick a branch under **Branch** (normally `main`) and choose **Install**. The repository includes the compiled plugin, so installation needs neither Git nor npm. Once Clock is listed in the Valley Community marketplace, you can also install it from Settings → **Plugins** → **Community**. **Remove installation** keeps your alarms, timers and settings.

## Package

- `manifest.json`: readable English identity, version, and paired `author` / `authorUrl` arrays.
- `config.json`: runtime entry points, permissions, contributions, and storage declarations.
- `src/`: plugin interface.
- `locales/`: English, German, Spanish, French, and Simplified Chinese catalogs.
- `tests/`: package-owned checks using the portable SDK testkit; `tests/showcase/shots.json` describes the gallery pictures.
- `runtime/`: compiled installation artifact, including the package’s locale catalogs.
- `vendor/`: pinned SDK, testkit, and build-tool archives for independent development.
- `SHOWCASE.md` and `gallery/`: the showcase shown on the website and in Valley's plugin details, with every picture in a dark and a light version.

The package’s `manifest.name` and `manifest.description` catalog entries translate its identity, including while disabled. Missing translations fall back to this package’s English catalog. A plugin never falls back to Valley’s catalog or another plugin’s catalog.

## Code block

A `clock` fence draws Clock in a note. The first of `world`, `timer` and `countdown` present picks the kind; otherwise the block is the analog face.

| Kind | Keys | Shows |
| --- | --- | --- |
| Clock face | `city` (also `zone`, `tz`: a Clock city or an IANA zone; omit for local time), `seconds: false` | The analog face, the city, its time (12/24 h from Valley's General setting) and its offset |
| World clocks | `world` as a list or `Zurich, Tokyo` | One row per city with its time, day and offset |
| Timer button | `timer` (`25m`, `1h30m`, `90s`, `0:45`, bare minutes; at most 999 h), optional `label` | A Start timer button that starts a real Clock timer and opens the panel; hidden while Timer is switched off |
| Countdown | `countdown` (`YYYY-MM-DD`, optional ` HH:mm[:ss]`, local time), optional `label` | Time left, then Reached once the moment has passed |

Live blocks tick once a second only while they are on screen. A block Clock cannot read shows one plain line naming the problem. Settings → Markdown → Code blocks lists these examples.

## Development and releases

Use Node 24.19.0 and npm 11.17.0. From this repository, run:

```sh
npm ci
npm run check
```

The check validates types and package boundaries, runs the package tests, and rebuilds `runtime/`. It requires no Valley source checkout. Keep the rebuilt runtime, locale files, dependency lock, and vendored tools with each release. Increment the package and manifest versions together.

Valley release maintainers explicitly import the compiled artifact into the application’s `plugins.lock.json`; building Valley does not build or read this repository. All privileged work uses declared SDK capabilities, authenticated IPC, and explicit grants. Disabling or unloading the plugin releases its subscriptions and resources.

## Workflow integration

The backend publishes `workflow.provider` version `1.0.0` through the injected SDK. Workflow can start, pause, resume, or cancel timers, and create, enable, or disable alarms. Timer-finished and alarm-fired triggers contain `record`, `occurrenceId`, `scheduledAt`, and `firedAt`. Use Workflow conditions for filtering.

One backend owner serializes alarm and timer writes, notification scheduling, and changes from every Clock surface. Closing a surface does not stop its timers or alarms: they are scheduled with the host, which wakes the backend for their occurrences, actions and rings, so the backend starts on first use and stops after ten idle minutes; disabling Clock unloads it. Recurring alarm schedules are replenished after each occurrence. Finished timers ring with Stop and Snooze like alarms; Snooze (from the notification, the timer card, or the `timer.snooze` command and Workflow action) rings again after the alarm snooze minutes, and a pending snooze survives a reload; a timer that has not finished is refused as not applied. Stopwatch and Pomodoro retain their existing session formats and behavior. Stopwatch controls use that same backend owner, including while every Clock surface is closed. `stopwatch.get` returns elapsed milliseconds and the session/revision required by `stopwatch.start`, `stopwatch.stop`, `stopwatch.lap`, and `stopwatch.reset`; stale versions and cancelled queued actions fail before saving. The visible stopwatch face derives time from timestamps and keeps its dedicated 3 ms display loop without backend polling.

Clock preserves optional opaque causal receipts in timer and alarm records. Finished occurrences are deduplicated in the bounded `workflow-occurrences.json` ledger, including host replay during backend startup. Ring repeats do not retrigger workflows, and occurrences missed while Valley was not running do not start catch-up runs. Delivery and partial persistence failures are surfaced; Workflow must not automatically retry actions with uncertain outcomes. The ledger and event dispatch are separate operations, so a crash between them can lose an event rather than replay a potentially duplicated action.

Clock snapshots contain timers, alarms, ringing state, Pomodoro profiles and stopwatch laps without a single primary collection. No selector is declared; select the desired field explicitly in Workflow before iterating.

## License

MIT — see [LICENSE](LICENSE).
