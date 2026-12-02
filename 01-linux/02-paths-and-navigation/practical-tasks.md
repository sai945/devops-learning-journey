
# Linux - Practical Tasks

## Task 1: Set Up a Small Project Folder

### Objective

Create the following directory structure:

```text
/root/projects/
├── webapp/
│   ├── README.txt
│   └── src/
│       └── main.txt
└── api/
    └── README.txt
```

### Commands

```bash
mkdir -p /root/projects/webapp/src
mkdir -p /root/projects/api

echo webapp > /root/projects/webapp/README.txt
echo src > /root/projects/webapp/src/main.txt
echo api > /root/projects/api/README.txt
```

### Verification

```bash
find /root/projects -type f
```

Check file contents:

```bash
cat /root/projects/webapp/README.txt
cat /root/projects/webapp/src/main.txt
cat /root/projects/api/README.txt
```

Expected contents:

- webapp
- src
- api

---

## Task 2: Set Up Config-per-Environment Layout

### Objective

Create separate configuration directories for development, staging and production.

### Expected Structure

```text
/root/deploy/
├── dev/
│   └── settings.txt
├── staging/
│   └── settings.txt
└── prod/
    └── settings.txt
```

### Commands

```bash
mkdir -p /root/deploy/{dev,staging,prod}

echo dev > /root/deploy/dev/settings.txt
echo staging > /root/deploy/staging/settings.txt
echo prod > /root/deploy/prod/settings.txt
```

### Verification

```bash
find /root/deploy -type f
```

Check contents:

```bash
cat /root/deploy/dev/settings.txt
cat /root/deploy/staging/settings.txt
cat /root/deploy/prod/settings.txt
```

Expected contents:

- dev
- staging
- prod

---

## Key Learning

Practical knowledge gained:

1. Created nested directory structures.
2. Used absolute paths.
3. Used relative paths.
4. Worked with the Linux filesystem.
5. Created environment-specific configuration layouts.
6. Verified file locations and contents.
