# Commands - Listing files

## Basic listing

```bash
ls
ls /etc
```

## Long-format listing

```bash
ls -l /etc
```

## Hidden files

```bash
ls
ls -a
```

## Human-readable sizes

```bash
ls -h
```

## Sort by modification time

```bash
ls -t
```

## Combined listing

```bash
ls -lah
ls -lah ~
```

## Count directory entries

```bash
ls /etc | wc -l
```

## Filter hidden entries

```bash
ls -a ~ | grep '^\.'
```

## Command help

```bash
ls --help
man ls
```

## Important symbols

- `|` - pipe: sends output to another command.
- `>` - redirects output into a file, replacing existing contents.
- `~` - represents the current user's home directory.
- `.` - represents a hidden filename prefix when used in the grep pattern.