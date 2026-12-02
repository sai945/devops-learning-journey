
# Linux - Paths and Navigation Commands

## 1. Display Current Directory

```bash
pwd
```

Displays the current working directory.

## 2. List Root Directory

```bash
ls /
```

Lists files and directories under the filesystem root.

## 3. Navigate to an Absolute Path

```bash
cd /etc
```

Moves to the /etc directory.

## 4. Navigate to a Relative Path

```bash
cd notes
```

Moves into the notes directory inside the current directory.

## 5. Move to Parent Directory

```bash
cd ..
```

Moves one directory level up.

## 6. Navigate to Home Directory

```bash
cd ~
```

Moves to the current user's home directory.

## 7. Navigate to Home Using cd

```bash
cd
```

Also moves to the current user's home directory.

## 8. Display Directory Contents

```bash
ls
```

Lists entries in the current directory.

## 9. Create Nested Directories

```bash
mkdir -p /root/projects/webapp/src
```

Creates all missing parent directories.

## 10. Create Files with Exact Contents

```bash
echo webapp > README.txt
echo src > main.txt
```

Creates files and writes the specified text into them.

## Important Notes

- Absolute paths begin with `/`.
- Relative paths start from the current directory.
- `.` represents the current directory.
- `..` represents the parent directory.
- `~` represents the current user's home directory.
