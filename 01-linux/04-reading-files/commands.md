# Commands - Reading files

## cat

Print the complete contents of a file.

```bash
cat /etc/hostname
cat /etc/os-release
```

## head

Display the first 10 lines by default.

```bash
head /etc/os-release
head -n 3 /etc/os-release
```

## tail

Display the last 10 lines by default.

```bash
tail -n 5 /etc/passwd
```

## wc

Count lines.

```bash
wc -l /etc/passwd
```

Count the output of another command.

```bash
ls /etc | wc -l
```

## less

Open a file in a scrollable viewer.

```bash
less /etc/services
less +G /var/log/dpkg.log
```

## less keyboard shortcuts

| Key | Action |
|---|---|
| Space or `f` | Page down |
| `b` | Page up |
| `g` | Go to top |
| `G` | Go to bottom |
| `/word` | Search forward |
| `n` | Next match |
| `?word` | Search backward |
| `q` | Quit |

## Follow logs

Start nginx:

```bash
systemctl start nginx
```

Generate requests:

```bash
curl -s localhost > /dev/null
curl -s localhost > /dev/null
```

Follow the nginx access log:

```bash
tail -f /var/log/nginx/access.log
```

Show the last 100 lines and follow:

```bash
tail -n 100 -f /var/log/nginx/access.log
```

Follow a log across rotation:

```bash
tail -F /var/log/nginx/access.log
```

Stop following:

```bash
Ctrl+C
```

## Search recent errors in a large log

```bash
grep -i error /var/log/app.log | tail -n 50
```

## Important operators

- `|` - sends command output into another command.
- `>` - redirects output and replaces the destination file contents.
- `>>` - appends output to an existing file.
- `/dev/null` - discards command output.