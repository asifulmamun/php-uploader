# Architecture

No framework, no routing, no database. Each PHP file is a page.

## Request flow

```
Browser
  |-- GET  /index.php            upload form (multipart, field file[])
  |-- GET  /desktop.php          drag-and-drop page, AJAX POST to upload.php
  |
  |-- POST /upload.php
  |       |- for each file: move_uploaded_file -> files/<timestamp>___<name>
  |       |- append header + direct link per file -> files.txt
  |       '- render "Uploaded files" page
  |
  |-- GET  /download/            read ../files.txt line by line
  |       '- line with "http" -> Download button + link, other lines -> text
  |
  '-- GET  /delete.php           truncate files.txt, unlink every file in files/
```

## Storage

| Path | What | In git |
|---|---|---|
| `files/` | Uploaded files, served directly by the web server | No (`.gitignore`) |
| `files.txt` | Upload log, one batch header + one URL per file | No (`.gitignore`) |
| `files-demo.txt` | Empty placeholder | Yes |

Direct link format:

```
{REQUEST_SCHEME}://{HTTP_HOST}{$dir_installed}/files/{stored name}
```

## Config

- `upload.php` `$dir_installed`: URL path of the install ('' at the web root).
- Time zone is hard-coded to `Asia/Dhaka` inside the upload loop.
- Upload size limits come from `php.ini` (`upload_max_filesize`, `post_max_size`, `max_file_uploads`).

## Front end

- `index.php`, `upload.php`: Bootstrap 4.1.3 CDN + `style.css`.
- `desktop.php`: Bootstrap 3.3.7 + jQuery 3.2.1 CDN, inline drag-and-drop script.
- `download/index.php`: inline CSS, no framework.
