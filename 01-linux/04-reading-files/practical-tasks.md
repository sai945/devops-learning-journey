# Practical tasks - Reading files


## Task 1: Summarise the /etc/passwd file

Create `/root/passwd-summary.txt` containing:

1. The total number of accounts.
2. The first three lines of `/etc/passwd`.
3. The last three lines of `/etc/passwd`.

### Commands

First, count the accounts:

```bash
wc -l /etc/passwd > /root/passwd-summary.txt
```

Append the first three lines:

```bash
head -n 3 /etc/passwd >> /root/passwd-summary.txt
```

Append the last three lines:

```bash
tail -n 3 /etc/passwd >> /root/passwd-summary.txt
```

### Verify Task 1

```bash
cat /root/passwd-summary.txt
```

Check that the file contains the account count, the first three lines and the last three lines.

---

## Task 2: Triage a large system file

Create `/root/services-triage.txt` containing:

1. The total line count of `/etc/services`.
2. The first 10 lines of `/etc/services`.
3. The last 10 lines of `/etc/services`.

### Commands

Count the lines:

```bash
wc -l /etc/services > /root/services-triage.txt
```

Append the first 10 lines:

```bash
head -n 10 /etc/services >> /root/services-triage.txt
```

Append the last 10 lines:

```bash
tail -n 10 /etc/services >> /root/services-triage.txt
```

### Verify Task 2

```bash
cat /root/services-triage.txt
```

Check that the file contains the line count, the beginning and the end of `/etc/services`.

---

## Important

- Use `>` for the first command to create or overwrite the output file.
- Use `>>` for the following commands to append content.
