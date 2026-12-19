# php-uploader

A tiny PHP file uploader you can drop into any web hosting: a sub-domain, the web root or a sub-folder. Visitors upload one or many files (by picking them or by drag and drop), and a download page lists every uploaded file as a direct link. No database, no Composer, no build step.

> **Warning:** there is no login. Anyone who can open the URL can upload any file, see every upload and delete them all. Run it only on a private or password-protected folder. See [docs/project-analysis.md](docs/project-analysis.md#known-issues-and-risks).

## About

| | |
|---|---|
| Author | Al Mamun ([asifulmamun](https://github.com/asifulmamun)) |
| Started | 26 December 2018 |
| Last code change | 6 February 2023 |
| Version | 1.1.0 |
| License | [MIT](LICENSE) |

History in short: started in December 2018, upload log added in 2019, download page in 2020, "clear all files" page in 2021, small fixes in 2023.

## Features

- Multiple file upload from a form (`index.php`) or by drag and drop (`desktop.php`)
- Any file type, size limited only by your `php.ini`
- Files saved with a date and time prefix, so names never clash
- Download page at `/download/` with a button per file
- "Clear All Files" link to wipe uploads

## Requirements

- PHP 5.6 or newer (tested on PHP 8.3)
- A web server that runs PHP (Apache, Nginx + PHP-FPM, or the PHP built-in server for local use)
- Write permission for the web server on the app folder

## Run locally (step by step)

1. Clone the repository:
   ```bash
   git clone https://github.com/asifulmamun/php-uploader.git
   cd php-uploader
   ```
2. Create the upload folder and the upload log (both are git-ignored):
   ```bash
   mkdir files
   touch files.txt
   ```
3. Open `upload.php` and set the install path. When you serve from the project folder itself, use an empty string:
   ```php
   $dir_installed = '';
   ```
4. Start the PHP built-in server:
   ```bash
   php -S 127.0.0.1:8000
   ```
5. Open http://127.0.0.1:8000 and upload a file.
6. Open http://127.0.0.1:8000/download/ to see it.

Note: the PHP built-in server does not set `REQUEST_SCHEME`, so the saved link starts with `://` and the download page shows it as plain text. On Apache it works as expected.

## Install on hosting (step by step)

1. Upload all files to the folder you want, for example `public_html/share/` (or the root of a sub-domain).
2. In that folder create an empty folder `files` and an empty file `files.txt`. Make sure PHP can write to both.
3. Open `upload.php` and set `$dir_installed` to the URL path of that folder:
   - Installed in a folder `share`: `$dir_installed = '/share';`
   - Installed at the root of a domain or sub-domain: `$dir_installed = '';`
4. If you need bigger uploads, raise `upload_max_filesize` and `post_max_size` in your hosting's PHP settings.
5. Protect the folder (for example with your hosting's "Directory Privacy" / basic auth).
6. Visit `yourdomain.com/share/` to upload and `yourdomain.com/share/download/` to download.

## Pages

| URL | What it does |
|---|---|
| `/` (`index.php`) | Upload form |
| `/desktop.php` | Drag-and-drop upload |
| `/upload.php` | Upload handler (form target) |
| `/download/` | List of uploaded files |
| `/delete.php` | Deletes all uploads and clears the list |

## Docs

- [AGENTS.md](AGENTS.md): guide for AI agents and contributors
- [docs/](docs/index.md): analysis, architecture and file structure
