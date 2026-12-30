# Linux OPPE Question - Question 1

## Problem Statement

You are setting up the configuration directory for a web server.

Write a Bash script in `~/se2001/oppe_1.1/setup.sh` that creates the following filesystem structure.

```text
~/se2001/oppe_1.1/
├── config/
│   ├── nginx.conf
│   ├── blog.conf
│   └── shop.conf
├── enabled/
│   ├── default.conf -> ../config/nginx.conf
│   ├── blog.conf -> ../config/blog.conf
│   └── shop.conf -> ../config/shop.conf
├── backup/
│   ├── nginx_backup.conf
│   └── blog_backup.conf
└── logs/
    ├── access.log
    ├── error.log
    └── latest.log -> access.log
```

### Requirements

1. Create all directories and regular files shown in the structure.
2. `enabled/default.conf`, `enabled/blog.conf`, and `enabled/shop.conf` must be symbolic links to their respective configuration files.
3. `backup/nginx_backup.conf` must be a hard link to `config/nginx.conf`.
4. `backup/blog_backup.conf` must be a hard link to `config/blog.conf`.
5. `logs/latest.log` must be a symbolic link to `logs/access.log`.
6. All symbolic links must store the relative paths exactly as shown in the directory structure.
7. All remaining files should be empty regular files.

## Instructions

- Write your script in `setup.sh`.
- The script should be executable by your user.
- All files and directories must be created inside `~/se2001/oppe_1.1/`.
- The script must not rely on the current working directory.
- Hard links must refer to the same inode as their respective source files.
- Symbolic links must be relative symbolic links, not absolute symbolic links.

## Constraints

- The parent directory `~/se2001/oppe_1.1/` will already exist.
- The script will be executed once in a clean environment.
- Do not create any additional files or directories.
