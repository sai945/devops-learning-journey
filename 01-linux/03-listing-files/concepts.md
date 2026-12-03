# Concepts - Listing files

## 1. Listing a folder

The `ls` command displays the contents of a folder.

- `ls` - lists the current directory.
- `ls /etc` - lists the contents of `/etc`.

## 2. Long-format listing

The `-l` option displays detailed information.

Example:

`ls -l /etc`

A long-format entry contains:

1. File type (`d` for directory, `-` for regular file).
2. Permissions.
3. Link count.
4. Owner.
5. Group.
6. File size in bytes.
7. Last modification date and time.
8. File or directory name.

For now, focus on the file type, size, date and name.

## 3. Hidden files

Files and directories whose names begin with a dot are hidden from normal `ls` output.

Examples:

- `.bashrc` - shell startup configuration.
- `.ssh/` - SSH configuration and files.
- `.aws/` - AWS configuration.
- `.kube/` - Kubernetes configuration.
- `.gitignore` - Git ignore rules.
- `.env` - project configuration.

Use `ls -a` to display hidden entries.

## 4. Human-readable sizes

The `-h` option displays file sizes in readable units, such as:

- 4.0K
- 12M
- 3.2G

## 5. Sorting by modification time

The `-t` option sorts entries by modification time, newest first.

## 6. Combining options

`ls -lah` combines:

- `-l` - long listing.
- `-a` - include hidden entries.
- `-h` - human-readable sizes.

## 7. Pipes

A pipe (`|`) sends the output of one command into another command.

Example:

`ls /etc | wc -l`

This counts the lines produced by the listing.

## 8. Counting lines

`wc -l` counts lines.

## 9. Filtering with grep

`grep` keeps only lines matching a pattern.

Example:

`ls -a ~ | grep '^\\.'`

This filters entries whose names begin with a dot.

## 10. Getting command help

Linux provides two useful ways to understand commands:

- `--help` - displays a short help summary.
- `man` - opens the full manual page.

Use `--help` first. Use `man` when you need more detailed information.