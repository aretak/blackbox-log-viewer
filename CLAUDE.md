# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies (requires Node 20.x, use nvm)
nvm use
yarn install

# Start development server (http://localhost:5173)
yarn start

# Production build
yarn build

# Preview production build (http://localhost:4173)
yarn preview
```

There is no automated test runner. The `test/` directory contains a browser-based manual test suite — open `test/index.html` in a browser to run it. There is no lint command configured in `package.json`.

## Architecture

This is a single-page application with no frontend framework (no React/Vue/Angular). It uses jQuery, Bootstrap 3, and vanilla ES modules, bundled with Vite as a PWA.

### Data pipeline

The core pipeline processes binary Betaflight blackbox log files:

1. **`src/flightlog_parser.js`** (`FlightLogParser`) — low-level binary decoder. Reads the raw BBL/TXT/BFL log format frame-by-frame, handling multiple frame types (I-frames, P-frames, E-frames, S-frames, G-frames). Firmware type is detected at parse time (Betaflight, iNav, Cleanflight, Baseflight).

2. **`src/flightlog_index.js`** (`FlightLogIndex`) — pre-scans the log file to build a seek index (`times[]`, `offsets[]`) so random access by time is O(log n). A log file can contain multiple independent logs separated by the start marker.

3. **`src/flightlog.js`** (`FlightLog`) — the main public API over a parsed log. Wraps `FlightLogParser` and `FlightLogIndex`, adds:
   - Chunk-based on-demand parsing with a `FIFOCache`
   - Merging of multiple frame types into a unified time series
   - ~15 computed/derived fields (attitude angles via `IMU`, PID sums, PID error, scaled RC commands)
   - Window-based smoothing per field

4. **`src/grapher.js`** (`FlightLogGrapher`) — renders everything onto `<canvas>` elements:
   - Main time-series graph (`graphCanvas`)
   - RC stick display (`stickCanvas`) via `src/sticks.js`
   - Craft model overlay (`craftCanvas`) via `src/craft_2d.js` / `src/craft_3d.js`
   - Spectrum analyser (`analyserCanvas`) via `src/graph_spectrum.js`

5. **`src/graph_spectrum.js`** / **`src/graph_spectrum_calc.js`** / **`src/graph_spectrum_plot.js`** — FFT analyser. `GraphSpectrumCalc` computes frequency data (FFT, frequency-vs-throttle heat map, frequency-vs-RPM); `GraphSpectrumPlot` renders it onto the analyser canvas.

### Application controller

**`src/main.js`** contains a single large `BlackboxLogViewer` closure that owns all application state: the current `FlightLog`, `FlightLogGrapher`, playback state, video sync offset, graph config, workspaces, bookmarks, etc. All UI event handlers are wired here using jQuery. UI panel visibility is controlled by toggling CSS classes on the `<html>` element (e.g. `has-log`, `has-video`, `has-analyser`, `has-map`).

### Graph configuration

**`src/graph_config.js`** (`GraphConfig`) holds the list of graphs and their fields. Each graph has `{label, height, fields[]}` and each field has `{name, friendlyName, curve: {offset, power, inputRange, outputRange, steps}, smoothing, color}`. `adaptGraphs()` maps the saved config against field names actually present in the current log.

User-saved graph configs are stored via **`src/pref_storage.js`** (`PrefStorage`), which uses `localStorage` in browser mode or `chrome.storage.local` in Chrome extension mode.

### Workspace system

Workspaces are named slots (0–9) each holding a `graphConfig` array. They are persisted to `PrefStorage` and can be exported/imported as JSON. `src/workspace-supafly.json` is the built-in default workspace set bundled at build time.

### Exports

- **`src/csv-exporter.js`** — dumps all log fields to CSV
- **`src/gpx-exporter.js`** — exports GPS track as GPX
- **`src/flightlog_video_renderer.js`** (`FlightLogVideoRenderer`) — uses `FlightLogGrapher` on off-screen canvases and `MediaRecorder` to export a WebM video

### Key conventions

- **Time is always in microseconds** throughout the codebase (blackbox timestamps, seek positions, window widths). Video time is in seconds; conversion happens at the boundary in `main.js`.
- **Function-based OOP** — constructors are plain functions (not ES6 classes), using closure-private state and `this.method = function()` for public API. Do not refactor to classes without good reason.
- `var` is used extensively in older files. Newer additions use `let`/`const`.
- jQuery is imported locally from `src/jquery.js` (re-exports the npm package). Third-party globals (`_`, `Modernizr`, `THREE`) are attached to `globalThis` in `src/vendor.js`.
- The `src/decoders.js` module attaches decode functions to `globalThis` (side-effect import pattern) and is imported via `import './decoders'` in parser files.
- **`src/flightlog_fielddefs.js`** is the single source of truth for field names, flight mode flags, disarm reasons, debug mode names, and hardware constants shared across the codebase.
