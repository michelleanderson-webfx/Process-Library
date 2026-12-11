# Process Library

Source for the **Process Library** live artifact: a single-file web app (`app/index.html`) for templates and runs of team processes, with search, step editor, and a team-name list.

## Layout
- `app/index.html`: the live app, as published.
- `data-backups/`: where private data backups go (files are git-ignored; see its README).

## Change log
| Date | What changed |
|---|---|
| 2026-12-11 | Initial save of the live app (version `1793192781-566b`) into the repo, added README and `data-backups/`. The Team Repository link's private share key (`sk=`) is replaced with `REDACTED_SHARE_KEY` because this repo is public. |
| 2026-12-11 | Added a **Backup** button (top bar, next to Team names). One click downloads `process-library-backup-YYYY-MM-DD.json` (all `procs` and `team` data, same shape as earlier backups) and saves a copy to the Google Drive `backups` folder. Needs two new capabilities declared on the artifact: `downloads` and `mcp` (Google Drive connector, `create_file`). Step images are stored as asset IDs only, not the image files. Built on the TEST artifact first; not yet published to live. |

## Working rules
- Never push to `main`; work on a branch and open a PR.
- Test changes in the private **TEST** copy of the artifact first, with the latest data backup loaded into it.
- Make small edits on top of the live file; never overwrite the live app with a whole folder.
- After a publish, tag the published version in GitHub.
- Every PR updates this README (what changed, date, how to test, how to restore).

## How to test
Open the TEST artifact, load the latest data backup, make the change, and check the list, the step editor and search still work.

Backup button: click **Backup**, accept the download prompt and any Google Drive permission prompt, then confirm the toast says "downloaded, saved to Google Drive", the file is in your downloads, and a new file appears in the Drive `backups` folder. Open the file and check it has `procs` and `team`.

## How to restore
Republish `app/index.html` from the last tagged release (put the real `sk=` share key back in the Team Repository link first). Data is stored separately from the app code, so restoring the app does not touch data; restore data from a file in `data-backups/`. To undo the Backup button, republish the previous tagged `app/index.html` and re-declare capabilities without `downloads` and `mcp`.
