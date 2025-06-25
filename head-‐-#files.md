

# Linux `head` Command Tutorial

The `head` command in Linux is a simple yet powerful utility used to display the beginning portion of a file. By default, it outputs the first 10 lines of a file to the standard output (terminal). This tutorial covers the `head` command, its options, and practical examples to help you master its usage.

## Table of Contents
- [Overview](#overview)
- [Syntax](#syntax)
- [Common Options](#common-options)
- [Examples](#examples)
  - [Basic Usage](#basic-usage)
  - [Specifying Number of Lines](#specifying-number-of-lines)
  - [Displaying Bytes Instead of Lines](#displaying-bytes-instead-of-lines)
  - [Using with Multiple Files](#using-with-multiple-files)
  - [Combining with Other Commands](#combining-with-other-commands)
- [References](#references)

## Overview
The `head` command is commonly used to quickly inspect the start of text files, logs, or output streams. It is particularly useful for large files where viewing the entire content with commands like `cat` would be overwhelming. It is part of the GNU coreutils package and is available on most Linux distributions.

## Syntax
```bash
head [OPTION]... [FILE]...
```
- **OPTION**: Flags to modify the command's behavior (e.g., `-n`, `-c`).
- **FILE**: One or more files to process. If no file is specified, `head` reads from standard input.

## Common Options
- `-n <number>`: Display the first `<number>` lines (default is 10).
- `-c <number>`: Display the first `<number>` bytes.
- `-q`: Quiet mode; suppress file headers when processing multiple files.
- `-v`: Verbose mode; always show file headers when processing multiple files.
- `--help`: Display help information.
- `--version`: Display version information.

## Examples

### Basic Usage
Display the first 10 lines of a file named `sample.txt`.
```bash
head sample.txt
```
**Output** (assuming `sample.txt` contains more than 10 lines):
```
Line 1
Line 2
...
Line 10
```

### Specifying Number of Lines
Display the first 5 lines of `sample.txt`.
```bash
head -n 5 sample.txt
```
**Output**:
```
Line 1
Line 2
Line 3
Line 4
Line 5
```

To display the first 20 lines, use:
```bash
head -n 20 sample.txt
```
**Note**: You can also write `-5` instead of `-n 5` for brevity.

### Displaying Bytes Instead of Lines
Display the first 50 bytes of `sample.txt`.
```bash
head -c 50 sample.txt
```
**Output**: The first 50 bytes of the file, which may not align with line boundaries.

Example with a smaller byte count:
```bash
head -c 15 sample.txt
```
**Output** (if `sample.txt` starts with "Hello, World!\n"):
```
Hello, World!
```

### Using with Multiple Files
Display the first 3 lines of two files, `file1.txt` and `file2.txt`.
```bash
head -n 3 file1.txt file2.txt
```
**Output**:
```
==> file1.txt <==
Line 1 of file1
Line 2 of file1
Line 3 of file1

==> file2.txt <==
Line 1 of file2
Line 2 of file2
Line 3 of file2
```

To suppress file headers (quiet mode):
```bash
head -q -n 3 file1.txt file2.txt
```
**Output**:
```
Line 1 of file1
Line 2 of file1
Line 3 of file1
Line 1 of file2
Line 2 of file2
Line 3 of file2
```

### Combining with Other Commands
1. **Piping with `ls`**:
List the 5 most recently modified files in the current directory.
```bash
ls -lt | head -n 5
```
**Explanation**: `ls -lt` sorts files by modification time, and `head -n 5` shows the top 5.

2. **Piping with `grep`**:
Display the first 3 lines containing "error" in a log file.
```bash
grep "error" logfile.log | head -n 3
```
**Explanation**: `grep` filters lines with "error," and `head` limits the output to the first 3 matches.

3. **Reading Standard Input**:
Interactively type text and display the first 2 lines.
```bash
head -n 2
```
Type:
```
Line 1
Line 2
Line 3
```
Press `Ctrl+D` to end input. **Output**:
```
Line 1
Line 2
```

## References
- [GNU Coreutils Manual: head](https://www.gnu.org/software/coreutils/manual/html_node/head-invocation.html)
- [Linux Man Page: head](https://man7.org/linux/man-pages/man1/head.1.html)
- [GeeksforGeeks: head command in Linux](https://www.geeksforgeeks.org/head-command-linux-examples/)

