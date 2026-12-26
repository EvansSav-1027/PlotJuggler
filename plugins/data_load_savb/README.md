# SAV Log Loader (`data_load_savb`)

Opens SAV Helm OS `SensorDataLogger` flight-recorder logs (`logs/log_*_IST.bin`,
magic `SAVB`) directly in PlotJuggler 4 — no `sav_log_to_csv.py` step.

## Build and run

Standalone CMake project; it builds the plugin SDK at the version the app pins
(or uses an installed one) and fetches any missing dependency.

```bash
cmake -S plugins/data_load_savb -B build-savb -DCMAKE_BUILD_TYPE=Release
cmake --build build-savb -j
ctest --test-dir build-savb --output-on-failure
./run.sh --plugin-dir build-savb/bin      # then File → Load data → a .bin log
```

`--plugin-dir` replaces the default extension directory for that run; to keep
the marketplace plugins too, copy `build-savb/bin/libsavb_source_plugin.so`
(and its `.pjmanifest.json`) into the app's extension directory instead.

## What you get

What loading the CSV from `sav_log_to_csv.py` with PlotJuggler's CSV loader
gives, except for the GPS time stamps (below), so a layout made for the CSV
works on the `.bin` unchanged:

- One topic named after the file (`log_20261013_170242_IST`), with one field
  per CSV column — the same names, in the same order (the order is stored in
  the log's header), nothing added.
- One record per CSV row (one per logged tick), carrying that row's non-blank
  cells (but see the GPS time stamps below); a blank CSV cell is simply absent, as with the CSV loader. Text
  columns (`STATUS/active_behavior`, `BUILD/git_ref`, the UTC text columns) are
  strings, everything else float64; `nan`/`ovf` cells are NaN.
- Rows are built the way the decoder builds them: a record holds only what
  was logged on that tick. On-change messages (`GAIN`, `MODE`, `ORGN`, ...)
  appear only on the tick they changed; nothing is carried forward. The derived columns
  (`TIME/host_time`, `GPS/time` — `*_utc` in older logs — `SONAR/age_s`, `IMU/accel_cal/*`,
  `MAG/cal/*`, `MAG/accel_cal/*`) are recomputed from the logged values and
  `CAL`.
- Time axis: each row's `TIME/host_epoch_ns`, exactly as the log holds it (and
  `GPS/epoch_ns` likewise): local wall-clock time in newer logs, where the logger adds
  the host's UTC offset, true UTC in older ones (header column `TIME/host_time_utc`).
  The reading machine's time zone is never applied, unlike `sav_log_to_csv.py`, which
  shifts older logs to local time. The app's clock display defaults to UTC, which
  prints these stamps without a shift, so the time shown is the time in the log.
- GPS time stamps: a row with a `GPS/epoch_ns` has its `GPS/*` and `GNSS_PPK/*` cells
  in a second record stamped at that epoch, when the receiver measured them,
  typically 0.1 s before the tick that logged them. An epoch more than 1 s
  before the row's clock, or after it, is ignored and the cells stay on the row.

A truncated tail (power cut) or corrupt stretch is skipped with a warning;
everything readable is kept.

The format is defined in `sav-os/src/hal/plugins_real/sensor_data_logger.cpp`;
this reader follows `sav-os/tools/sav_log_to_csv.py`. Formats are read from the
log's own FMT records, so new or changed messages need no plugin change — only
a framing change (`kFormatVersion` bump) does.
