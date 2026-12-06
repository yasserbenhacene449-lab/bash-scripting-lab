# Lab: Bash Scripting – Lecture 1: Introduction

**Date:** 2026-12-06
**Environment:** Ubuntu (my VM) · reference lecture uses a Linux desktop (KDE)
**Reference:** Bash Scripting Course by Osama Sbeih (Security Jordan playlist), Lecture 1 (Introduction)

---

## 🎯 Objective

Understand what a Bash script is, create the first script, run it, and check its file permissions.

---

## 1. Running a Command Directly

```bash
echo "Osama Sbeih"
# Osama Sbeih
```

A command typed in the terminal runs once and is gone. A script saves commands in a file so they can be run again.

---

## 2. Creating a Script File

```bash
nano intro.sh
```

The lecture's example script:

```bash
#!/bin/bash
mkdir osama
ls
```

| Line | Meaning |
|---|---|
| `#!/bin/bash` | **Shebang:** tells the system to run the file with Bash |
| `mkdir osama` | creates a folder named `osama` |
| `ls` | lists the current directory |

Save in nano with `Ctrl + O`, `Enter`, then exit with `Ctrl + X`.

---

## 3. Running the Script with `bash`

```bash
bash intro.sh
```

This works even without execute permission, because `bash` reads the file as input.

---

## 4. Checking the File with `ls -lah`

```bash
ls -lah
# total 12K
# drwxr-xr-x  2 user user 4.0K ... .
# drwxr-xr-x 42 user user 4.0K ... ..
# -rw-r--r--  1 user user   18 ... intro.sh
```

| Part | Meaning |
|---|---|
| `-l` | long format (permissions, owner, size, date) |
| `-a` | include hidden files (`.` and `..`) |
| `-h` | human-readable sizes (4.0K instead of 4096) |

**Observation:** the file permissions are `-rw-r--r--`. There is **no `x`**, so the file is not executable yet. The file size is 18 bytes (the lecture's `echo` version of the script).

---

## 5. Making the Script Executable

Not shown in the screenshots, but it is the logical next step:

```bash
chmod +x intro.sh
ls -l intro.sh
# -rwxr-xr-x ... intro.sh
./intro.sh
```

| Way to run | Needs `x` permission? |
|---|---|
| `bash intro.sh` | No |
| `./intro.sh` | Yes |

---

## 6. Common Mistakes and Fixes

| Mistake | Result | Fix |
|---|---|---|
| `./intro.sh` without execute permission | `Permission denied` | `chmod +x intro.sh` or `bash intro.sh` |
| Missing shebang line | Script may run with a different shell | Start with `#!/bin/bash` |
| Running `bash intro.sh` from another folder | `No such file or directory` | `cd` to the folder or use the full path |
| Running the script twice with `mkdir osama` | `mkdir: cannot create directory: File exists` | `mkdir -p osama` |
| Spaces vs no spaces in `echo` output | Unexpected output | Quote the text: `echo "Osama Sbeih"` |

---

## 🧪 My Practice (fill in with your own VM results)

```bash
mkdir ~/bash && cd ~/bash
nano hello.sh
```

Inside `hello.sh`:

```bash
#!/bin/bash
echo "Hello from my VM"
mkdir -p lab1
ls
```

Then:

```bash
bash hello.sh
ls -l hello.sh
chmod +x hello.sh
./hello.sh
```

---

## 📌 Command Summary

| Command | Purpose |
|---|---|
| `echo "text"` | Print text |
| `nano file.sh` | Create or edit a script |
| `#!/bin/bash` | Shebang: choose the interpreter |
| `bash file.sh` | Run a script with Bash |
| `ls -lah` | List files with details and hidden files |
| `chmod +x file.sh` | Add execute permission |
| `./file.sh` | Run an executable script |
| `mkdir -p dir` | Create a folder without error if it exists |

---

## 💡 Key Takeaways

1. A script is a saved list of commands that can be rerun.
2. Every script starts with a shebang: `#!/bin/bash`.
3. `bash script.sh` runs a script without execute permission; `./script.sh` needs `chmod +x`.
4. `ls -lah` shows permissions, owner, size, and hidden files.
5. Quote text in `echo` to keep spaces as written.
6. Test every script on a safe folder before using it on real data.

---

