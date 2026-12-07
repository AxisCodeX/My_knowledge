

# Linux Fundamentals

Linux commands allow us to interact with the operating system through the terminal. We can navigate directories, manage files, search text, inspect processes, and perform many other operations.


## 1. Navigation Commands

### `pwd` — Print Working Directory

Displays the absolute path of the current working directory.

```
pwd
```

### `ls` — List Directory Contents

Lists files and directories in the current directory.

```
ls          # List files and directories
ls -l       # Detailed listing
ls -a       # Include hidden files
ls -lh      # Human-readable file sizes
ls -la      # Detailed listing including hidden files
```

### `cd` — Change Directory

Used to navigate between directories.

```
cd folder       # Enter a directory
cd ..           # Move one directory up
cd ~            # Go to home directory
cd /            # Go to root directory
cd -            # Return to previous directory
```

## 2. File and Directory Management

### `mkdir` — Make Directory

Creates a new directory.

```
mkdir projects
mkdir -p projects/python/ml
```

`-p` creates parent directories if they don't exist.

### `touch` — Create a File

Creates an empty file if it doesn't exist. If it already exists, updates its modification timestamp.

```
touch notes.md
touch main.py
```

### `cp` — Copy Files and Directories

Copies files or directories from one location to another.

```
cp file.txt backup.txt       # Copy a file
cp file.txt folder/          # Copy into a directory
cp -r folder backup/         # Copy a directory recursively
```

### `mv` — Move or Rename

Moves files and directories. Also used to rename them.

```
mv file.txt folder/          # Move a file
mv old.txt new.txt           # Rename a file
mv folder1 folder2           # Move or rename a directory
```

### `rm` — Remove Files and Directories

Deletes files and directories.

```
rm file.txt                  # Remove a file
rm -r folder                 # Remove a directory recursively
rm -f file.txt               # Force removal without prompting
```

**Warning:** `rm` generally deletes files without moving them to the trash. Be especially careful with `rm -rf`.

## 3. Reading Files

### `cat` — Concatenate and Display Files

Displays the contents of a file.

```
cat notes.txt
cat file1.txt file2.txt
```

Can also be used to combine files.

```
cat file1.txt file2.txt > combined.txt
```

### `head` — First Lines of a File

Displays the first 10 lines by default.

```
head file.txt
head -n 5 file.txt
```

### `tail` — Last Lines of a File

Displays the last 10 lines by default.

```
tail file.txt
tail -n 5 file.txt
tail -f log.txt
```

`-f` continuously displays new content added to a file. Useful for monitoring logs.

## 4. Searching and Counting

### `grep` — Search Text

Searches for a specific pattern inside files.

```
grep "hello" file.txt
grep -i "hello" file.txt
grep -n "hello" file.txt
grep -r "hello" folder/
```

Useful options:

- `-i` : Ignore uppercase/lowercase differences.
    
- `-n` : Display matching line numbers.
    
- `-r` : Search recursively inside directories.
    
- `-v` : Display lines that do not match.
    

### `wc` — Word Count

Counts lines, words, and bytes in a file.

```
wc file.txt
wc -l file.txt       # Count lines
wc -w file.txt       # Count words
wc -c file.txt       # Count bytes
```

### `df` — Disk Free

Displays available and used disk space across mounted filesystems.

```
df -h
```

`-h` displays sizes in a human-readable format.

### `du` — Disk Usage

Displays the disk space used by files and directories.

```
du -h file.txt
du -sh folder/
du -h --max-depth=1
```

- `-s` : Show only the total.
    
- `-h` : Human-readable sizes.
    

**Remember the difference:**

- `df` tells you how much disk space is available.
    
- `du` tells you how much space files and directories consume.
    

## 5. Help and Documentation

### `man` — Manual Pages

Displays the manual/documentation of a command.

```
man ls
man grep
man cp
```

Useful navigation inside a manual:

- `Space` : Next page.
    
- `b` : Previous page.
    
- `/word` : Search for a word.
    
- `q` : Quit.
    

### `--help`

Many commands provide a short explanation of their usage and available options.

```
ls --help
cp --help
grep --help
```

### `help`

Displays help for Bash built-in commands.

```
help cd
help echo
help pwd
```

**Difference:**

- `man` provides detailed manual documentation.
    
- `--help` provides a quick usage reference.
    
- `help` is specifically for Bash built-in commands.
    

## 6. Output Redirection

Redirection allows us to send command output somewhere other than the terminal.

### `>` — Overwrite Redirection

Redirects output into a file. Creates the file if it doesn't exist and overwrites its contents if it does.

```
echo "Hello Linux" > notes.txt
```

### `>>` — Append Redirection

Adds output to the end of a file without removing existing content.

```
echo "New line" >> notes.txt
```

**Important difference:**

|Operator|Behaviour|
|---|---|
|`>`|Overwrites existing content|
|`>>`|Appends to existing content|

Both operators redirect standard output (stdout) by default.

## 7. Other Useful Basic Commands

### `clear` — Clear Terminal

Clears the visible terminal screen.

```
clear
```

### `echo` — Display Text

Prints text or variable values to the terminal.

```
echo "Hello World"
echo $HOME
```

### `find` — Find Files and Directories

Searches for files and directories based on specified conditions.

```
find . -name "notes.md"
find . -type f
find . -type d
```

- `.` means the current directory.
    
- `-name` searches by name.
    
- `-type f` searches for files.
    
- `-type d` searches for directories.
    

### `which` — Locate a Command

Displays the executable path of a command.

```
which python
which git
```

### `history` — Command History

Displays previously executed commands.

```
history
```

### `whoami` — Current User

Displays the username of the currently logged-in user.

```
whoami
```

---

## 8. Important Linux Concepts

### Absolute vs Relative Paths

**Absolute path:** The complete path starting from the root directory `/`.

```
/home/user/projects/main.py
```

**Relative path:** A path relative to the current working directory.

```
projects/main.py
```

### Special Path Symbols

|Symbol|Meaning|
|---|---|
|`/`|Root directory|
|`~`|Home directory|
|`.`|Current directory|
|`..`|Parent directory|
|`-`|Previous directory in commands such as `cd -`|

### Hidden Files

In Linux, filenames starting with `.` are hidden by default.

```
.bashrc
.git
.config
```

Use `ls -a` to display them.

### Command Flags

Flags modify the behaviour of commands.

```
ls -lh
```

Here, `-l` and `-h` are options that modify how `ls` displays information.

---

## 9. Quick Command Reference

|Command|Purpose|
|---|---|
|`pwd`|Show current directory|
|`ls`|List directory contents|
|`cd`|Change directory|
|`mkdir`|Create directory|
|`touch`|Create empty file|
|`cp`|Copy files/directories|
|`mv`|Move or rename|
|`rm`|Delete files/directories|
|`cat`|Display file contents|
|`head`|Display first lines|
|`tail`|Display last lines|
|`grep`|Search text|
|`wc`|Count lines, words, bytes|
|`df`|Show filesystem disk space|
|`du`|Show file/directory disk usage|
|`man`|Open manual|
|`help`|Help for Bash built-ins|
|`find`|Search files/directories|
|`echo`|Print text|
|`clear`|Clear terminal|
|`history`|Show command history|
|`which`|Locate executable|
|`whoami`|Show current username|

**Note:** Linux commands are case-sensitive. For example, `ls` and `LS` are different commands.