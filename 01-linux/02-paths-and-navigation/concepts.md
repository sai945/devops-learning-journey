
# Linux Filesystem - Concepts

## 1. Linux Filesystem Tree

Every file and directory in Linux exists within one filesystem tree.

The filesystem has one root directory:

`/`

Unlike Windows, Linux does not use separate drive letters such as C: and D:.

## 2. Important Linux Directories

| Directory | Purpose |
|---|---|
| / | Root of the filesystem |
| /etc | System-wide configuration |
| /var | Variable data, logs and caches |
| /home | Regular users' home directories |
| /root | Root user's home directory |
| /tmp | Temporary files |
| /usr | Installed software and libraries |
| /bin | Essential command binaries |
| /dev | Device files |
| /proc | Process and kernel information |
| /sys | Kernel and device information |
| /opt | Optional software |
| /srv | Service data |
| /mnt | Temporary mount points |
| /media | Removable media mount points |

## 3. Absolute Paths

An absolute path describes the complete location of a file or directory starting from the filesystem root `/`.

Example:

`/etc/nginx/nginx.conf`

Other examples:

- /var/log/syslog
- /home/alice/notes.txt

Characteristics:

- Always starts with `/`.
- Works from any current directory.
- Provides the complete location.

## 4. Relative Paths

A relative path describes a location starting from the current working directory.

Example:

If the current directory is:

`/home/alice`

Then:

- notes.txt = /home/alice/notes.txt
- photos/summer.jpg = /home/alice/photos/summer.jpg
- ../bob/notes.txt = /home/bob/notes.txt

## 5. Special Path Symbols

| Symbol | Meaning |
|---|---|
| / | Filesystem root |
| . | Current directory |
| .. | Parent directory |
| ~ | Current user's home directory |

## 6. Absolute vs Relative Paths

| Absolute Path | Relative Path |
|---|---|
| Starts with / | Does not start with / |
| Full location | Location from current directory |
| Works from anywhere | Depends on current directory |
| Example: /home/alice/file.txt | Example: file.txt |

## DevOps Relevance

Understanding filesystem paths is important when:

- Managing Linux servers.
- Configuring applications.
- Working with Dockerfiles.
- Managing Kubernetes volumes.
- Writing shell scripts.
- Configuring CI/CD pipelines.
- Managing application configuration files.
