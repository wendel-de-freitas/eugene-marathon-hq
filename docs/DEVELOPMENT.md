# Eugene Marathon Training HQ: developer notes

Build, run and deploy details moved here from the README.

## What is in here

| Folder | Contents |
|---|---|
| `app/` | The app page. `gen.py` generates `plan.json`; `garmin.py` turns each workout into Garmin's workout format; `build.py` assembles `index.html` from the `new_*` pieces and the base in `index_prev.html`. |
| `share/` | `card.html`, the standalone page that draws a run card and hands it to the phone's share sheet. It reads the run from the link's `#` fragment and stores nothing. |
| `tools/` | `card.py`, a Python version of the card for generating images offline. |

## Building

```
cd app
python3 gen.py      # writes plan.json
python3 build.py    # writes index.html
```

`share/card.html` is a single static file and can be hosted anywhere.
