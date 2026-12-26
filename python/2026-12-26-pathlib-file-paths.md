# Working with Files Using pathlib

**Date:** 2026-12-26 · **Category:** Python

## What it is
`pathlib` is the standard-library module for file-system paths. Instead of passing strings
to `os.path.join`, `os.listdir` and `open`, you work with `Path` objects that know how to
join, split, search, read and write themselves.

## Why it matters
- Code is shorter and reads like what it does: `config_dir / "settings.toml"`.
- The same code works on Windows (`\`) and Linux/macOS (`/`); `Path` picks the right
  separator.
- Built-ins and most libraries accept `Path` objects directly: `open()`, `shutil.copy()`,
  `pandas.read_csv()` and many more.

## Key points
- **Join** with `/`: `Path("data") / "raw" / "2026.csv"`.
- **Parts:** `.name` (`app.log`), `.stem` (`app`), `.suffix` (`.log`), `.parent`,
  `.parents[n]`.
- **Change parts:** `.with_suffix(".txt")`, `.with_name("other.log")`.
- **Read/write small files:** `.read_text()`, `.write_text()`, `.read_bytes()`. Pass
  `encoding="utf-8"` so results don't depend on the OS default.
- **Create folders:** `.mkdir(parents=True, exist_ok=True)`, safe to call repeatedly.
- **Search:** `.iterdir()` (one level), `.glob("*.csv")`, `.rglob("*.log")` (recursive).
- **Checks:** `.exists()`, `.is_file()`, `.is_dir()`, `.stat().st_size`.
- **Locations:** `Path.home()`, `Path.cwd()`, and `Path(__file__).resolve().parent` for
  "the folder this script lives in", which is more reliable than the current directory.
- `.rename()` returns the new path; `.unlink(missing_ok=True)` deletes a file.

## Example
```python
from pathlib import Path
import tempfile

root = Path(tempfile.mkdtemp()) / "project"

logs = root / "logs" / "2026" / "12"
logs.mkdir(parents=True, exist_ok=True)
(logs / "app.log").write_text("ERROR disk full\nINFO ok\n", encoding="utf-8")
(logs / "worker.log").write_text("INFO started\n", encoding="utf-8")

p = logs / "app.log"
print(p.name, p.stem, p.suffix)               # app.log app .log
print(p.parent.name, p.parents[1].name)       # 12 2026
print(p.with_suffix(".txt").name)             # app.txt
print(p.relative_to(root))                    # logs/2026/12/app.log

for log in sorted(root.rglob("*.log")):       # recursive search
    errors = [l for l in log.read_text(encoding="utf-8").splitlines()
              if l.startswith("ERROR")]
    print(f"{log.name:<11} {log.stat().st_size:>3} bytes, {len(errors)} error(s)")
# app.log      24 bytes, 1 error(s)
# worker.log   13 bytes, 0 error(s)

archived = p.rename(p.with_name("app-archived.log"))
print(archived.exists(), p.exists())          # True False
```
For big files, keep streaming line by line with `with p.open(encoding="utf-8") as f:`
instead of `read_text()`, which loads the whole file into memory.

## Takeaway
Use `Path` everywhere you would have used a path string: join with `/`, search with
`glob`/`rglob`, and locate project files relative to `Path(__file__)`.
