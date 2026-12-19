# Project analysis

## What it is

A self-hosted "drop files here" page. A visitor picks or drags files, the server stores them under `files/` with a timestamped name, and the download page lists every upload as a direct link. A "Clear All Files" link wipes everything. It was made to share files quickly through a sub-folder or sub-domain of any PHP hosting.

- Version: 1.1.0 (`About.txt`)
- Author: Al Mamun (asifulmamun), the only committer
- License: MIT (2018)
- Size: 9 source files, about 300 lines in total

## History (from git)

| Date | What changed |
|---|---|
| 2018-12-26 | Initial commit (repo created on GitHub the same day) |
| 2019-02-05 | Upload log in `files.txt` |
| 2020-06-30 | Download page (`download.php`), demo files, `files/` folder |
| 2021-10-01 | Download page moved to `download/index.php`, `files/` and `files.txt` git-ignored, `delete.php` (clear all) added |
| 2023-02-06 | Last change: small edits to upload, download and index pages |

## Features

- Multiple file upload from a form (`index.php`) or by drag and drop (`desktop.php`).
- Any file type; size is limited only by `upload_max_filesize` and `post_max_size` in `php.ini`.
- Stored names: `DD-MM-YYYY__at__hh-ii-sss-AM___original_name` (spaces become `_`).
- Every upload batch is appended to `files.txt` with a header line and one direct link per file.
- `download/` renders `files.txt`: header lines as text, links with a Download button.
- `delete.php` empties `files.txt` and deletes all files in `files/`.

## Configuration

Only one setting, in `upload.php`:

```php
$dir_installed = '/php-uploader'; // URL path where the app lives, '' at the web root
```

It is used to build the direct link written to `files.txt`. The old README mentions `'/share'`; the code default is `'/php-uploader'`.

## Known issues and risks

Security (the app is open to anyone who can reach the URL):

1. **No authentication** on upload, download or delete.
2. **Any file type is accepted and stored inside the web root.** An uploaded `.php` file can be run by opening its link, which gives remote code execution on shared hosting.
3. **`delete.php` deletes everything on a plain GET**, so any visitor or crawler can wipe all uploads.
4. **XSS on the download page**: lines from `files.txt` (which contain user-chosen file names) are echoed without escaping.
5. `chmod($file, 7777)` uses a decimal number, not octal `0777`; the resulting mode is wrong (and world-writable files are a bad idea anyway).
6. `files.txt` sits in the web root, so the full upload list is public at `/files.txt`.

Bugs:

1. `upload.php` reads `count($_FILES['file']['name'])` before checking the field exists, so opening it directly raises a warning (PHP 8: TypeError) before the redirect.
2. The redirect to `index.php` does not `exit`, so the page keeps running.
3. The batch header time in `files.txt` is written before `date_default_timezone_set('Asia/Dhaka')`, so it uses the server zone while file names use Dhaka time.
4. `$_SERVER['REQUEST_SCHEME']` is empty on some servers (including the PHP built-in server). The link then starts with `://`, and the download page shows it as text without a Download button.
5. `files/` and `files.txt` are git-ignored, so a fresh clone fails until both are created by hand.
6. `desktop.php` loads Bootstrap 3 while the other pages use Bootstrap 4; the AJAX result injects the full `upload.php` HTML page into a div.
7. The page title in `index.php` names a specific business ("Shamim Enterprise"), left over from one install.

Repository hygiene:

- Git history contains about 250 files that were uploaded through the app in 2020 (photos, signatures and several documents whose names suggest national ID scans). They were deleted from the tree later but remain in history, and the repository is public. Only a history rewrite (for example `git filter-repo`) and a force push remove them.
- No secrets, keys or passwords were found in the current tree.

## Suggested next steps (not done)

1. Add a simple password or HTTP basic auth in front of the whole folder.
2. Store uploads outside the web root, or block script execution in `files/` (for example an `.htaccess` with `php_flag engine off` and `RemoveHandler .php`).
3. Make delete a POST with a confirmation and a token.
4. Escape output on the download page.
5. Decide whether to rewrite git history to drop the 2020 uploads.
