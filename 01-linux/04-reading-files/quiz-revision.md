# Quiz and revision - Reading files

## Important commands

| Command | Purpose |
|---|---|
| `cat` | Prints the complete file |
| `head` | Displays the first 10 lines |
| `head -n 3` | Displays the first 3 lines |
| `tail` | Displays the last 10 lines |
| `tail -n 5` | Displays the last 5 lines |
| `wc -l` | Counts lines |
| `less` | Opens a scrollable file viewer |
| `less +G` | Opens a file at the bottom |
| `tail -f` | Follows a file as new lines are added |
| `tail -F` | Follows a file across log rotation |
| `grep -i` | Searches without case sensitivity |

## Scenario: Finding errors in a huge log

**Question:**

A service is misbehaving. The log at `/var/log/app.log` is 2 GB. You need to find recent database errors. What do you do?

**Correct answer:**

```bash
grep -i error /var/log/app.log | tail -n 50
```

**Why?**

- `grep -i error` searches for error messages without case sensitivity.
- `tail -n 50` displays the last 50 matching lines.
- The pipe (`|`) passes the matching output to `tail`.

This avoids printing the entire 2 GB log file.

## Remember

- Use `cat` for short files.
- Use `head` to inspect the beginning.
- Use `tail` to inspect the end.
- Use `wc -l` to count lines.
- Use `less` to navigate large files.
- Use `tail -f` to monitor live logs.
- Use `tail -F` when log rotation matters.
- Use `grep` with `tail` to investigate recent errors.
- Use `>>` to append output to a file.