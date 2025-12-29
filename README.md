# Offline Parquet Inspector (DuckDB-Wasm, Arrow-native)

This project is a **single-file HTML app** for inspecting local `.parquet` files **offline** in your browser using **DuckDB-Wasm**. It is designed to stay responsive and avoid the “JavaScript object explosion” that happens when you convert big results into arrays of objects.

It uses **Arrow-native result handling** so query results stay in **Apache Arrow** format as long as possible.

---

## What it can do

- **Load a local Parquet file** (no upload, no server-side code).
- **Explore schema** (auto-populates column pickers).
- **Build queries quickly**:
  - Pick displayed columns
  - Sort (and click-to-sort on table headers)
  - Limit / offset
  - Sampling (Bernoulli)
  - Regex filter (RE2 syntax via DuckDB)
  - “Find value” (contains/exact)
- **SQL editor**: edit SQL directly and run it.
- **Stats panel**:
  - row count (optionally sampled)
  - null count
  - approx distinct
  - Top K values per selected column
- **Distance mode**: adds `__dist` using `damerau_levenshtein()` against an anchor string.

---

## Why it’s fast (or at least *faster than the usual browser approach*)

### 1) Arrow-native results (avoids `res.toArray()`)
DuckDB-Wasm returns results as Arrow IPC. Instead of converting the whole result set into a giant JavaScript array of objects, the app keeps the result as an **Arrow Table** and reads values row-by-row from Arrow vectors.

That matters because the common approach…

- `const rows = res.toArray().map(...)`

…creates tons of JS objects/strings and pressures the GC. This version avoids that pattern and pulls values from Arrow vectors only when building the visible table.

### 2) Chunked DOM rendering
Even if you have “only” 50k rows, inserting them all into the DOM in one go can freeze the page. This version renders the table in **small chunks per animation frame** so the UI stays responsive.

### 3) Debounced text filters
Regex/find text inputs wait for you to pause typing (short debounce) before rerunning the query, which prevents the “type one character, run a full scan” meltdown.

---

## What it cannot do (limits and gotchas)

### Returning *huge* result sets
Even though Arrow-native handling reduces JS-side overhead, DuckDB still has to:
- execute the query
- produce the Arrow result
- send it from worker to main thread

If you run a query that returns **hundreds of thousands or millions of rows**, you’ll still hit memory/time walls.

**Practical guidance**
- Keep `LIMIT` to something like **1k–50k** for interactive inspection.
- Use **sampling** for quick exploration.
- Use **filters** to narrow results instead of “load everything”.

### Memory usage
DuckDB-Wasm runs inside a WebAssembly module with its own memory, plus:
- Arrow buffers for query results
- browser memory overhead for DOM/table text

Browsers are not databases with unlimited RAM. If you see RAM usage climbing:
- reduce `LIMIT`
- reduce the number of selected columns
- avoid “SELECT *” on wide tables
- prefer sampling
- reload the page to fully reset memory (the cleanest hard reset in WASM-land)

### “Disk” / persistent storage
This app loads the Parquet file from a `File` handle. DuckDB can stream pieces of Parquet, but:
- the browser still controls how data is buffered
- using persistent storage (like OPFS/IndexedDB) is possible, but it’s a bigger feature and not in this version

---

## Folder layout and required files

Serve the folder over HTTP (even offline). Workers and WASM won’t work from `file://`.

### Quick start

```bash
cd <your-folder>
python -m http.server 8000
# open http://localhost:8000/index3u11.html
```

### Required files (same folder as the HTML)

- `index3u11.html` (the app)
- `duckdb-browser.mjs`
- `duckdb-browser-mvp.worker.js`
- `duckdb-mvp.wasm`

### Vendor modules (importmap)

The HTML uses an import map that expects:

- `./vendor/apache-arrow/Arrow.dom.mjs`
- `./vendor/tslib/tslib.es6.mjs`
- `./vendor/flatbuffers/mjs/flatbuffers.js`

If those paths change, update the `<script type="importmap">` section.

---

## How the app works (high level)

1. **Init DuckDB**
   - Loads the WASM and starts the DuckDB worker.
2. **Register Parquet**
   - Registers the selected file so DuckDB can read it via the browser file APIs.
3. **Run query**
   - Built query (from UI) or raw SQL editor.
   - Executes in DuckDB worker.
   - Receives results as Arrow IPC.
   - Decodes into an Arrow `Table`.
4. **Render**
   - Table is built with a sticky header.
   - Rows are appended in small chunks to keep the UI responsive.
   - Top loading bar stays active until render completes.

---

## Performance knobs

If you want the UI to stay snappy:

- Lower **Limit**
- Narrow selected columns
- Use **Sample %**
- Use a more selective filter early (regex/find)
- Avoid sorting on very large outputs (sorting has real cost)

---

## Common troubleshooting

### It doesn’t work from file://
You must use an HTTP server. Example:

```bash
python -m http.server 8000
```

### WASM/worker 404
Make sure these resolve in the browser Network tab:
- `/duckdb-mvp.wasm`
- `/duckdb-browser-mvp.worker.js`
- `/duckdb-browser.mjs`

### “apache-arrow” / “tslib” / “flatbuffers” module errors
Those mean the import map paths don’t match your folder layout. Fix the import map paths or move files into the expected locations.

---

## Notes about this specific version

This README describes the **Arrow-native / chunked render** version found in `index3u11.html`. fileciteturn1file0
