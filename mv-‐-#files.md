

# Tutorial: Using the Linux `mv` Command

The `mv` command in Linux is used to move or rename files and directories. It is a versatile tool for file management in the terminal. This tutorial explains the command's syntax, options, and provides practical examples.

## Table of Contents
- [Syntax](#syntax)
- [Common Options](#common-options)
- [Examples](#examples)
  - [Renaming a File](#example-1-renaming-a-file)
  - [Moving a File to a Directory](#example-2-moving-a-file-to-a-directory)
  - [Moving Multiple Files](#example-3-moving-multiple-files)
  - [Renaming a Directory](#example-4-renaming-a-directory)
  - [Moving with Backup](#example-5-moving-with-backup)
  - [Preventing Overwrites](#example-6-preventing-overwrites)
- [References](#references)

## Syntax
```bash
mv [options] source destination
```
- **source**: The file or directory to move or rename.
- **destination**: The target location or new name.
- If `destination` is a directory, the source is moved into it.
- If `destination` is a file name, the source is renamed or moved to that name.

## Common Options
- `-i`: Interactive mode; prompts before overwriting files.
- `-f`: Force mode; overwrites files without prompting.
- `-n`: No-clobber; prevents overwriting existing files.
- `-b`: Creates a backup of the destination file before overwriting (adds `~` suffix).
- `-u`: Update; moves only if the source is newer than the destination or if the destination doesn't exist.
- `-v`: Verbose; displays details of the operation.

For a full list of options, run `man mv` in the terminal.

## Examples

### Example 1: Renaming a File
Rename `document.txt` to `notes.txt` in the same directory.
```bash
mv document.txt notes.txt
```
**Explanation**: The file `document.txt` is renamed to `notes.txt`. If `notes.txt` exists, it will be overwritten unless options like `-i` or `-n` are used.

### Example 2: Moving a File to a Directory
Move `file.txt` to the `/home/user/docs` directory.
```bash
mv file.txt /home/user/docs/
```
**Explanation**: The file is relocated to the specified directory. Ensure the destination directory exists, or the command will fail.

### Example 3: Moving Multiple Files
Move `file1.txt`, `file2.txt`, and `file3.txt` to the `backup` directory.
```bash
mv file1.txt file2.txt file3.txt backup/
```
**Explanation**: Multiple files can be moved to a directory by listing them before the destination.

### Example 4: Renaming a Directory
Rename the directory `old_folder` to `new_folder`.
```bash
mv old_folder new_folder
```
**Explanation**: The directory and its contents are renamed. If `new_folder` exists and is a directory, `old_folder` will be moved inside it.

### Example 5: Moving with Backup
Move `data.txt` to a directory with backup enabled.
```bash
mv -b data.txt /home/user/docs/
```
**Explanation**: If `data.txt` exists in `/home/user/docs/`, a backup (e.g., `data.txt~`) is created before overwriting.

### Example 6: Preventing Overwrites
Move `report.txt` to `/home/user/docs/` without overwriting existing files.
```bash
mv -n report.txt /home/user/docs/
```
**Explanation**: If `report.txt` exists in the destination, the command skips the move, preserving the existing file.

## References
- [GNU Coreutils: mv command](https://www.gnu.org/software/coreutils/manual/html_node/mv-invocation.html)
- [Linux man page for mv](https://linux.die.net/man/1/mv)
- [GeeksforGeeks: mv command in Linux](https://www.geeksforgeeks.org/mv-command-linux-examples/)

