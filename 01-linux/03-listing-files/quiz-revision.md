# Quiz and revision - Listing files

## Important revision points

| Command | Purpose |
|---|---|
| `ls` | Lists current directory contents |
| `ls /etc` | Lists a specific directory |
| `ls -l` | Displays long-format details |
| `ls -a` | Includes hidden entries |
| `ls -h` | Displays human-readable sizes |
| `ls -t` | Sorts newest entries first |
| `ls -lah` | Combines long, all and human-readable options |
| `wc -l` | Counts lines |
| `grep` | Filters matching lines |
| `ls --help` | Displays command help |
| `man ls` | Opens the ls manual |

## Quiz: Looking up a forgotten flag

**Question:**

You want to list files in `/var/log` sorted by size, but you don't remember which flag `ls` uses for that. What should you do?

**Correct answer:**

Run `ls` with the `--help` flag and skim the output, or pipe it through `grep` to filter for the flag you want.

**Why?**

`--help` quickly displays the command's available options. You can use the information to identify the correct flag rather than guessing.

## Remember

- Use `ls -a` to show hidden entries.
- Use `ls -lah` for detailed listings with readable sizes.
- Use `wc -l` to count lines.
- Use pipes (`|`) to combine commands.
- Use `--help` first when you forget a command option.
- Use `man` for detailed command documentation.