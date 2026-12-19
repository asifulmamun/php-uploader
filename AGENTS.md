# php-uploader - agent guide

php-uploader is a tiny, framework-free PHP page that lets anyone upload one or many files to a web server, lists the uploaded files as direct links, and can wipe them all. There is no database, no build step and no login.

Version (from `About.txt`): 1.1.0. Default branch: `master`. Author: Al Mamun (asifulmamun). License: MIT.

## Stack

- Plain PHP (works on PHP 5.6 to 8.3; tested with 8.3 built-in server).
- Bootstrap 4.1.3 and Bootstrap 3.3.7 + jQuery from public CDNs. No npm, no Composer.
- Storage: the `files/` folder (uploads) and `files.txt` (upload log). Both are git-ignored and must be created on the server.

## Hard rules

1. Keep it dependency-free: no Composer, no npm, no build step. It must keep working by copying files to shared hosting.
2. Never commit `files/`, `files.txt` or any uploaded file. Git history already holds old uploads (see `docs/project-analysis.md`).
3. Do not print or copy the contents of uploaded files or of `files.txt` into docs, logs or messages.
4. Treat every change as public-facing: the app has no authentication, so any new endpoint is open to the internet.
5. Escape output in new code (`htmlspecialchars`). Existing pages do not.
6. Code comments and technical docs in English.

## Run locally

```bash
mkdir -p files && touch files.txt
# set $dir_installed = '' in upload.php when serving from the repo root
php -S 127.0.0.1:8000
```

Open http://127.0.0.1:8000. Full steps: [README.md](README.md).

## Where things are

| File | Role |
|---|---|
| `index.php` | Upload form (multiple files, posts to `upload.php`) |
| `desktop.php` | Drag-and-drop upload page (jQuery AJAX to `upload.php`) |
| `upload.php` | Saves files to `files/`, appends direct links to `files.txt`. Config: `$dir_installed` |
| `download/index.php` | Reads `files.txt` and shows each link with a Download button |
| `delete.php` | Empties `files.txt` and deletes everything in `files/` |
| `style.css` | Styles for `index.php` and `upload.php` |
| `About.txt` | Author, version, limits |

## Docs and workflow

- Map of docs: [docs/index.md](docs/index.md)
- Analysis and known issues: [docs/project-analysis.md](docs/project-analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Plans: `docs/plans/`
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, and writing a work log |
