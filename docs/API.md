# API
All elements are standalone form-associated custom elements exposing actual value and native input/change events.
- `jubilee-bellhop`: count 0–99, reversible Undo and form reset.
- `jubilee-lantern-switch`: boolean checked value; visualPosition for animation continuity.
- `jubilee-pump-range`: integer 0–100 setter/value; native pointer and keyboard slider.

- `jubilee-stamp-check`: boolean checked value.
- `jubilee-ticket-radio`: Matinee, Evening, or Late show.
- `jubilee-pencil-field`: native text value, maximum 60 code units.

- `jubilee-page-tabs`: Scene, Color, Timing native tab selection plus keyboard navigation.
- `jubilee-bellows-progress`: value setter/getter bounded integer 0–100, native progress.
- `jubilee-rosette-rating`: native rating 0–5, clear.

- `jubilee-envelope-notice`: message setter; shown message value or null.
- `jubilee-kite-help`: hint setter and open boolean.
- `jubilee-tally-stepper`: bounded integer value setter/getter.

- `jubilee-magnifier-search`: query,selected; matches array.
- `jubilee-suitcase-intake`: selected file metadata array; no upload.
- `jubilee-alarm-countdown`: duration,remaining milliseconds,running.

- `jubilee-carbon-copy`: text setter, copy promise, value {text,copied}.
- `jubilee-file-accordion`: value is selected label or null.
- `jubilee-tape-band`: value {low,high}; 0–100 noncrossing.

- `jubilee-pigment-picker`: value returns exact hexadecimal color.
- `jubilee-lock-visibility`: value is visibility boolean; password getter returns input only to explicit caller.
- `jubilee-trolley-order`: value ordered list; selected item remains identified after reorder.

- `jubilee-calendar-flip`: ISO date setter and getter; bounds 2026–2028.
- `jubilee-label-dispenser`: value array of up to five unique nonempty labels.
- `jubilee-binocular-compare`: value integer 0–100; exact layer clipping percentage.

- `jubilee-horn-volume`: value {level,muted,effective}; no autoplay.
- `jubilee-typewriter-note`: value string, maximum 160, no storage or network.
- `jubilee-balance-allocation`: value {left,right}, sum exactly 12.

- `jubilee-skate-position`: value {x,y}, integers 0–100; pointer cancellation restores both.
- `jubilee-storybook-mark`: value {page,saved}; integer 1–300, no persistent storage.
- `jubilee-sift-filter`: value selected category array; matches ordered list; empty shows all.

- `jubilee-signal-priority`: value urgent, normal or low.
- `jubilee-pocket-stopwatch`: value {elapsed,running,laps}; millisecond durations.
- `jubilee-booth-review`: value confirmed selection or null.

- `jubilee-reel-history`: value current snapshot text; up to 20 snapshots.
- `jubilee-curtain-dialog`: value scene or null; native dialog, Escape cancels.
- `jubilee-telescope-zoom`: value percent 100–300 in increments of 10.

- `jubilee-card-sort`: value {key,ascending,records}; stable equal-key order.
- `jubilee-thermometer-convert`: value {celsius,fahrenheit,unit}; -40–100°C.
- `jubilee-capsule-export`: data setter; download() requests download; value metadata or null.

- `jubilee-engine-retry`: task callback accepts AbortSignal; value {state,attempt}.
- `jubilee-ruler-split`: value split integer 20–80; cancel restores drag starting point.
- `jubilee-dayclock-schedule`: value {start,end,duration,overnight}, duration in minutes.

- `jubilee-toolchest-check`: value selected tools array; true native indeterminate parent.
- `jubilee-telegraph-shortcut`: value recorded chord string or null; no global key listener or interception of reserved commands.
- `jubilee-clapper-slate`: draft validated values and exact calculated timecode; value committed snapshot or null.
