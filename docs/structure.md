# Structure

```
php-uploader/
|-- index.php            Upload form (multiple files)
|-- desktop.php          Drag-and-drop upload page (jQuery AJAX)
|-- upload.php           Upload handler, writes files/ and files.txt; $dir_installed config
|-- delete.php           Clears files.txt and deletes all files in files/
|-- download/
|   '-- index.php        Lists files.txt entries with Download buttons
|-- style.css            Styles for index.php and upload.php
|-- About.txt            Author, version 1.1.0, limits
|-- files-demo.txt       Empty placeholder
|-- LICENSE              MIT, 2018 Al Mamun
|-- README.md            What it is, history, setup
|-- .gitignore           Ignores files/ and files.txt
|-- AGENTS.md            Main agent guide
|-- CLAUDE.md            Points to AGENTS.md
|-- skills/
|   '-- task-log-manage/SKILL.md   Task and log workflow
'-- docs/
    |-- index.md               Map of docs
    |-- project-analysis.md    Features, history, issues
    |-- architecture.md        Request flow, storage, config
    |-- structure.md           This file
    |-- plans/                 Plans (empty)
    |-- tasks/index.md         Task table (empty)
    '-- logs/                  Work logs + index (do not read unless needed)

Created on the server, not in git:
|-- files/               Uploaded files
'-- files.txt            Upload log
```
