# Concepts - Reading files

## 1. cat - Print the whole file

The `cat` command prints the contents of a file to the terminal.

Examples:

```bash
cat /etc/hostname
cat /etc/os-release
```

Use `cat` for short files. For large files, use `less`, `head` or `tail`.

## 2. head - Read the beginning

The `head` command displays the first 10 lines by default.

Use `-n` to specify the number of lines.

```bash
head /etc/os-release
head -n 3 /etc/os-release
```

## 3. tail - Read the end

The `tail` command displays the last 10 lines by default.

Use `-n` to specify the number of lines.

```bash
tail -n 5 /etc/passwd
```

It is useful when checking the most recent entries in a log file.

## 4. wc - Count lines, words and bytes

The `wc` command counts information in a file.

The `-l` option counts lines.

```bash
wc -l /etc/passwd
```

It can also count the output of another command through a pipe.

```bash
ls /etc | wc -l
```

## 5. less - Read large files

The `less` command opens a file in a scrollable viewer.

```bash
less /etc/services
```

Useful keyboard controls:

- `Space` or `f` - page down.
- `b` - page up.
- `g` - jump to the top.
- `G` - jump to the bottom.
- `/word` - search forward.
- `n` - next search match.
- `?word` - search backward.
- `q` - quit.

To open a file directly at the bottom:

```bash
less +G /var/log/dpkg.log
```

## 6. Following logs with tail -f

The `tail -f` command follows a log file and displays new lines as they are added.

Before following the nginx access log in this lab, start nginx and generate requests:

```bash
systemctl start nginx
curl -s localhost > /dev/null
curl -s localhost > /dev/null
tail -f /var/log/nginx/access.log
```

Press `Ctrl+C` to stop following the log.

### Useful variations

- `tail -n 100 -f` - displays the last 100 lines and then follows new lines.
- `tail -F` - keeps watching a file across log rotation.

## 7. System logs

Common locations and commands:

- `/var/log/syslog` - system-wide log on many Linux systems.
- `journalctl -f` - follows systemd journal messages.

## 8. Log investigation

When investigating a large log file, use commands that avoid printing the entire file.

Example:

```bash
grep -i error /var/log/app.log | tail -n 50
```

This filters lines containing `error` without case sensitivity and displays the last 50 matching lines.