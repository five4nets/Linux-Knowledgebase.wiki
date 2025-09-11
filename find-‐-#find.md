The `find` command is a powerful and versatile tool for searching for files and directories within a specified directory hierarchy in Linux. It can locate files based on a variety of criteria, including name, type, size, modification time, and permissions.

### Basic Syntax

The basic syntax for the `find` command is:

`find [path] [expression]`

* **`[path]`**: The directory where the search will begin. A period (`.`) represents the current directory.
* **`[expression]`**: The criteria used to search for files. This can include options, search terms, and actions.

***

### Common Search Criteria

#### 1. By Name 📛
To find a file by its name, use the `-name` option. This is case-sensitive. For case-insensitive searches, use `-iname`. Wildcards (`*` and `?`) are commonly used with this option.

**Example: Find a file named `report.txt` in the current directory.**
`find . -name "report.txt"`

**Example: Find all `.log` files in the `/var/log` directory.**
`find /var/log -name "*.log"`

**Example: Find a file named `project.md` or `Project.md` in the home directory.**
`find ~ -iname "project.md"`

#### 2. By Type 📂
Use the `-type` option to search for files of a specific type. Common types include:

* `f`: regular file
* `d`: directory
* `l`: symbolic link
* `c`: character device
* `b`: block device

**Example: Find all directories in the current directory.**
`find . -type d`

**Example: Find all symbolic links in the `/etc` directory.**
`find /etc -type l`

#### 3. By Size ⚖️
To find files based on their size, use the `-size` option followed by the size and a unit. The size can be specified with a prefix:

* `c`: bytes
* `k`: kilobytes (1024 bytes)
* `M`: megabytes (1024 kilobytes)
* `G`: gigabytes (1024 megabytes)

Prefixes can also be used to specify a size range:

* `+`: greater than
* `-`: less than
* No prefix: exactly

**Example: Find all files larger than 100 MB in the `/home` directory.**
`find /home -type f -size +100M`

**Example: Find all files exactly 5 KB in size.**
`find . -type f -size 5k`

***

### Combining Criteria

You can combine multiple criteria using logical operators. The default is **AND**, which means all conditions must be met. You can also use **OR** (`-o`) and **NOT** (`!`).

**Example: Find all files ending in `.txt` or `.log` in the current directory.**
`find . -name "*.txt" -o -name "*.log"`

**Example: Find all files with names that do not contain `.conf` in `/etc`.**
`find /etc ! -name "*.conf"`

***

### Advanced Actions

The `find` command's true power comes from its ability to perform actions on the located files. The most common action is `-exec`, which executes a command on each file found.

The syntax for `-exec` is:

`-exec [command] {} \;`

* `[command]`: The command to be executed.
* `{}`: A placeholder for the file path found by `find`.
* `;`: Terminates the `-exec` command. It is often escaped with a backslash (`\`) to prevent the shell from interpreting it.

#### 1. Delete Files 🗑️
The `-delete` option is a safer and more efficient alternative to `-exec rm` for deleting files.

**Example: Find and delete all `.bak` files older than 30 days.**
`find . -name "*.bak" -mtime +30 -delete`

#### 2. Change Permissions 🔒
You can change file permissions using `chmod` with `-exec`.

**Example: Find all shell scripts and make them executable for the owner.**
`find . -name "*.sh" -type f -exec chmod u+x {} \;`

#### 3. Copy/Move Files ➡️
You can move or copy files to a new location.

**Example: Find all files named `data.csv` and move them to `/tmp/backups`.**
`find . -name "data.csv" -exec mv {} /tmp/backups/ \;`

***

### Time-Based Searches ⌛

The `find` command can also search for files based on their modification, access, or change times.

* `-mtime`: files modified `n` days ago.
* `-atime`: files accessed `n` days ago.
* `-ctime`: file status (inode) changed `n` days ago.

The number `n` can be a positive or negative integer:
* `+n`: more than `n` days ago.
* `-n`: less than `n` days ago.
* `n`: exactly `n` days ago.

**Example: Find all files modified within the last 7 days.**
`find . -mtime -7`

**Example: Find all files that have not been accessed in the last 60 days.**
`find /var -atime +60`