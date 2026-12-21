# priority-matrix
Simple html-App to help prioritize things

A small, single-file web app for ranking projects by pairwise comparison
(inspired by the bullet-journal "prioritisation matrix").

## Features
- Add, edit, pause/resume and delete projects (name + short description)
- 1 vs 1 comparisons in random order: "Which is more important?"
- Paused projects keep their votes; only missing pairs are asked when they return
- Undo last vote (Backspace), keyboard voting (← / →)
- Warning when there are more than 50 comparisons
- Ranking by wins, equal wins share a place
- Optional bullet-journal matrix view
- Export as PDF (via the browser's print dialog → "Save as PDF")
- Backup/restore as JSON; data is stored in the browser (localStorage)

## Usage
Open `index.html` in any modern browser. No build step, no dependencies.

## License
Apache License 2.0, see [LICENSE](LICENSE).
