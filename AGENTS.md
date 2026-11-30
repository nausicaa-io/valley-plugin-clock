# Clock integration rules

- Read `README.md` and the workspace plugin skill before changes.
- The backend Clock owner is the only writer for stopwatch sessions and the only writer and scheduler for alarms and timers. Renderer stores mirror its snapshots and issue mutations through the SDK; closing a surface must not stop its background operation.
- Preserve JSON/JSONL storage, stopwatch and Pomodoro sessions, UI undo, timer limits, and existing settings. Never introduce a dataset migration.
- Refill recurring alarm schedules after occurrences. Use host occurrence IDs for persisted deduplication; repeated ring ticks and missed catch-up occurrences must not trigger Workflow.
- Preserve opaque host causal receipts on records and restore them when publishing completion events. Report uncertain side effects without automatic retries.
- Verify `tests/backendOwner.test.ts`, `tests/workflow.test.ts`, and affected timer/alarm/interface tests. Integrations must use only public SDK contracts, never another plugin's source or files.

- Notification schedules and completion handling belong to the backend. Calendar/To-Do reminder offsets preserve Off, explicit choices and absolute reminders; date-only items require an explicit time. Persist occurrence recovery before notification and never replay a missed alarm or timer. Pomodoro recovery advances once into a paused phase. The host owns notification audio; UI sound players are for previews only.

## Decisions

- Settings and session snapshots are stored in JSON and alarm/timer lists in JSONL under the data folder. No SQL datasets and no packaged legacy migration logic; preserve existing values during one-time storage transfers.
- Clock uses its analog face only: never reintroduce a Clock display setting or a clock-specific analog/digital command. The Stopwatch display setting stays separate.
- The footer clock is a core System footer item (id `time`), not a Clock contribution; its display options live in Valley's Appearance settings.

### Stopwatch

- Digital and analog stopwatch faces request updates every 3ms on a dedicated loop only while the running stopwatch view is mounted and the document is visible. Stop the loop on pause, tab change, sidebar close or unmount, and never rerender the whole sidebar at that rate. Bind its timers and visibility listeners to the rendered face's `ownerDocument`/`defaultView`, not the hidden plugin controller window.

### Timer presets

- Each preset row is: optional visible name input, then one compact integrated `hr : min : sec` duration field, then the remove control, then inline validation. Validation messages sit in that same row beside the duration and remove button, never below the input. Never a multiline text area, separate Edit screens or ordering buttons; the full duration stays in one visual field.
- Duration fields are compact, Valley-sized and single-line, with hour/minute/second labels shown once above the list and aligned over the duration columns; no oversized digits or repeated label rows. Hours are limited to 999 in preset settings and the right-sidebar timer.
- The + add button sits below the rows, spans the combined name and duration input widths including their gap, matches their height, and centres its plus.
- Timer names share a 40-character maximum for typed and pasted input in preset settings and the right sidebar.
- Right-sidebar preset buttons size to their content and wrap onto new rows; never force long durations into fixed narrow grid cells or let labels paint beyond button bounds. Buttons and tooltips show only the duration; the optional saved name is applied when the timer starts and shows on the resulting timer card, not on the shortcut.

### Pomodoro, alarms, World Clock

- Pomodoro settings and profile creation controls belong in the Pomodoro chooser modal header, never in the right-sidebar panel header. The chooser uses a compact modal top inset, so the generic modal body padding leaves no oversized gap before the first profile row.
- The chooser's + creates a profile and opens that profile's detail settings; Pomodoro name editing preserves spaces while typing.
- Alarm and Timer cards and Pomodoro Settings rows reorder by dragging the items themselves, with their own glyph as the drag image and the standard drop indicator. World Clock stays reorderable in both surfaces, but its visible grip appears only in Settings, never in the right sidebar; its Settings remove button keeps a right-side inset.
- Danger buttons keep a solid, readable red hover state. Plugin settings glyphs match a React Icon path without importing a second React runtime.
