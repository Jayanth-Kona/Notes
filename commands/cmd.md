# Windows CMD Cheat Sheet

A compact reference for essential Windows Command Prompt commands.

## 1. Basic Commands

| Command | Description |
|---|---|
| `echo Hello` | Print text |
| `cls` | Clear terminal |
| `dir` | List files and folders |
| `dir /b` | List names only |
| `tree /f` | Display directory structure |
| `code .` | Open current directory in VS Code |
| `start .` | Open current directory in File Explorer |
| `exit` | Close CMD |

## 2. Directory Navigation

| Command | Description |
|---|---|
| `cd` | Show current directory |
| `cd folder` | Enter a folder |
| `cd ..` | Go back one directory |
| `cd \` | Go to current drive's root directory |
| `cd /d C:\` | Switch to C drive root |
| `cd /d D:\Projects` | Switch drive and directory |
| `cd %USERPROFILE%` | Go to user home directory |

## 3. File Operations

| Operation | Command |
|---|---|
| Create empty file | `type nul > file.txt` |
| Write to file | `echo Hello > file.txt` |
| Append to file | `echo Hello >> file.txt` |
| Delete file | `del file.txt` |
| Rename file | `ren old.txt new.txt` |
| Copy file | `copy source.txt destination.txt` |
| Copy multiple files | `copy *.txt D:\Backup\` |

**Important: `>` vs `>>`**

- `>` overwrites the destination file. Existing content is removed and replaced.
- `>>` appends content to the destination file. Existing content is preserved.
- Neither operator deletes or modifies the source file when copying its contents.

**Copying files:**

```cmd
copy source.txt destination.txt
```

Creates a copy of `source.txt` at the destination. The original file remains unchanged.

**Moving files:**

```cmd
move source.txt destination\
```

Moves the file to the destination. It is removed from its original location.

## 4. Folder Operations

| Operation | Command |
|---|---|
| Create folder | `mkdir folder` |
| Create nested folders | `mkdir parent\child` |
| Delete empty folder | `rmdir folder` |
| Delete folder recursively | `rmdir /s /q folder` |
| Move folder | `move source destination` |
| Copy folder and contents | `xcopy source destination /E /I` |

**Note:** `/s /q` deletes the folder and all its contents without confirmation. Use carefully.

## 5. Loops and Conditions

### FOR Loop

```cmd
for %i in (1 2 3) do echo %i
```

Create multiple files:

```cmd
for %f in (f1 f2 f3) do type nul > %f.txt
```

Loop through files:

```cmd
for %f in (*.txt) do echo %f
```

### IF Condition

Check if a file exists:

```cmd
if exist file.txt echo File exists
```

Check if a folder exists:

```cmd
if exist folder\ echo Folder exists
```

IF-ELSE:

```cmd
if exist file.txt (
    echo Exists
) else (
    echo Not found
)
```

**Note:** Use `%%i` instead of `%i` inside `.bat` and `.cmd` files.

## 6. Searching

Find a file in the current directory and subdirectories:

```cmd
dir /s /b filename.txt
```

Find files by extension:

```cmd
dir /s /b *.py
```

Search for text inside a file:

```cmd
find "hello" file.txt
```

Case-insensitive content search:

```cmd
find /i "hello" file.txt
```

## 7. Version and Path Checking

### Version

| Command | Description |
|---|---|
| `ver` | Windows version |
| `python --version` | Python version |
| `node --version` | Node.js version |
| `git --version` | Git version |
| `ffmpeg -version` | FFmpeg version |

### WHERE

Find the location of an installed executable:

```cmd
where python
where git
where node
```

## 8. Pipes and Redirection

| Command | Description |
|---|---|
| `command > file.txt` | Write output to file (overwrite) |
| `command >> file.txt` | Append output to file |
| `command1 \| command2` | Pass output to another command |
| `command1 && command2` | Run second command if first succeeds |
| `command1 & command2` | Run both commands sequentially |

---

**Reminder:** CMD uses `%variable` in interactive FOR loops and `%%variable` in batch scripts.