# Practical tasks - Listing files

## Task 1: Inventory /etc and /root

Create the answers directory:

```bash
mkdir -p /root/answers
```

### 1. Count entries inside /etc

```bash
ls /etc | wc -l > /root/answers/etc-count.txt
```

### 2. List hidden entries inside /root

```bash
ls -a /root | grep '^\.' > /root/answers/root-hidden.txt
```

Check that `.bashrc` appears in the output.

### 3. Save a long listing of /etc

```bash
ls -lah /etc > /root/answers/etc-long.txt
```

### Verify Task 1

```bash
cat /root/answers/etc-count.txt
cat /root/answers/root-hidden.txt
cat /root/answers/etc-long.txt
```

## Task 2: Compare /home and /bin

### 1. Save the contents of /home

```bash
ls /home > /root/home-contents.txt
```

### 2. Count entries inside /home

```bash
ls /home | wc -l > /root/home-count.txt
```

### 3. Count entries inside /bin

```bash
ls /bin | wc -l > /root/bin-count.txt
```

### Verify Task 2

```bash
cat /root/home-contents.txt
cat /root/home-count.txt
cat /root/bin-count.txt
```
