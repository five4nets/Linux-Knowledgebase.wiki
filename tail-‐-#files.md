

# Linux `tail` Command Tutorial

The `tail` command in Linux displays the last part (tail) of one or more files. It's commonly used to monitor log files or view the end of large files. This tutorial explains the `tail` command, its options, and provides practical examples.

## Table of Contents
- [Basic Syntax](#basic-syntax)
- [Common Options](#common-options)
- [Examples](#examples)
- [References](#references)

## Basic Syntax
```bash
tail [OPTION]... [FILE]...
```
- **OPTION**: Flags to modify the command's behavior (e.g., `-n`, `-f`).
- **FILE**: The file(s) to display. If no file is specified, `tail` reads from standard input.

## Common Options
- `-n <number>` or `--lines=<number>`: Show the last `<number>` lines of the file. Default is 10 lines.
- `-f` or `--follow`: Monitor the file in real-time, displaying new lines as they are appended (useful for log files).
- `-c <number>` or `--bytes=<number>`: Show the last `<number>` bytes of the file.
- `-q` or `--quiet`: Suppress headers when processing multiple files.
- `-v` or `--verbose`: Show headers with file names when processing multiple files.
- `--help`: Display help information.
- `--version`: Show the command's version.

## Examples

### 1. Display the Last 10 Lines of a File
View the last 10 lines of `access.log`:
```bash
tail access.log
```
**Output**: Shows the last 10 lines of the file.

### 2. Display a Specific Number of Lines
Show the last 20 lines of `error.log`:
```bash
tail -n 20 error.log
```
**Output**: Displays the last 20 lines.

### 3. Monitor a File in Real-Time
Monitor `server.log` for new entries (useful for live logs):
```bash
tail -f server.log
```
**Output**: Shows the last 10 lines and updates as new lines are added. Press `Ctrl+C` to exit.

### 4. Display a Specific Number of Bytes
Show the last 100 bytes of `data.txt`:
```bash
tail -c 100 data.txt
```
**Output**: Displays the last 100 bytes.

### 5. View Multiple Files
Display the last 5 lines of two files, `file1.txt` and `file2.txt`:
```bash
tail -n 5 file1.txt file2.txt
```
**Output**: Shows the last 5 lines of each file, with headers indicating the file names.

### 6. Suppress File Headers for Multiple Files
Use `-q` to avoid headers when viewing multiple files:
```bash
tail -q -n 5 file1.txt file2.txt
```
**Output**: Shows the last 5 lines of each file without headers.

### 7. Combine with Other Commands
View the last 10 lines of a sorted file:
```bash
sort data.txt | tail
```
**Output**: Displays the last 10 lines of the sorted output.

### 8. Monitor a Growing File with a Specific Number of Lines
Monitor `app.log` starting with the last 15 lines:
```bash
tail -n 15 -f app.log
```
**Output**: Shows the last 15 lines and updates as new lines are appended.

## References
- [GNU Coreutils: tail command documentation](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html)
- [Linux man page for tail](https://man7.org/linux/man-pages/man1/tail.1.html)
- [Tecmint: Tail Command Examples](https://www.tecmint.com/monitor-linux-log-files-using-tail-command/)

