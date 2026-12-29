# File name checker

Find the file and folder names that Windows, OneDrive or SharePoint will reject, and get a script that renames them.

**[Use it online](https://tinyforgetools.pages.dev/fix-file-names-for-windows-and-onedrive)**, or download [file-name-checker.html](file-name-checker.html) and open it in a browser. It works offline and has nothing to install.

## What it finds

- Forbidden characters: `" * : < > ? / \ |`
- A space or dot at the end of a name, and for OneDrive a space at the start
- Names Windows reserves, such as `aux.txt` and `CON`
- Names that differ only in capitals
- Accents stored in two parts, as some Macs do
- Paths that are too long. It lists them, but does not shorten them.

## How renaming works

The page cannot rename files itself. It writes `rename-files.sh` for Mac and Linux, or `rename-files.ps1` for Windows. Save the script next to the folder you checked, not inside it.

| | Mac or Linux | Windows PowerShell |
|---|---|---|
| Preview, changes nothing | `bash rename-files.sh` | `powershell -ExecutionPolicy Bypass -File .\rename-files.ps1` |
| Rename | add `--apply` | add `-Apply` |
| Put the old names back | add `--undo` | add `-Undo` |

The script skips a file rather than overwrite another one. Pause any sync and keep a backup before you rename.

## Privacy

The page reads names only and uploads nothing. The downloaded copy has a browser rule that blocks it from contacting any server.

## Testing

The scripts were tested on real files on Windows (Windows PowerShell and PowerShell 7), macOS and Ubuntu. The tool was built with AI assistance.

More free tools: [tinyforgetools.pages.dev](https://tinyforgetools.pages.dev/). Found a mistake? Open an issue or write to tinyforge.m@icloud.com.

MIT licence.
