
# Linux Fundamentals – Practical Lab

## 1. Introduction
Linux is an open-source operating system widely used in servers, networking, and cybersecurity.

## 2. Objective
To understand basic Linux commands, directory structure, file management, and permissions.

## 3. Basic Linux Commands

| Command | Purpose |
|---|---|
| pwd | Displays current directory |
| ls | Lists files and folders |
| cd | Changes directory |
| mkdir | Creates a directory |
| touch | Creates an empty file |
| cat | Displays file contents |
| cp | Copies files |
| mv | Moves or renames files |
| rm | Removes files |
| whoami | Displays current username |
| uname -a | Displays system information |
| ip addr | Displays network interfaces |

## 4. File Permissions

Linux uses three permission categories:

- r = Read
- w = Write
- x = Execute

Example:

```bash
ls -l
```

To change file permissions:

```bash
chmod 644 filename.txt
```

## 5. Practical Exercises

### Exercise 1: Check Current Directory
```bash
pwd
```

### Exercise 2: List Files
```bash
ls -la
```

### Exercise 3: Create a Lab Directory
```bash
mkdir cybersecurity-lab
cd cybersecurity-lab
```

### Exercise 4: Create a File
```bash
touch notes.txt
```

### Exercise 5: Check User Information
```bash
whoami
```

### Exercise 6: Check Network Interfaces
```bash
ip addr
```

## 6. Security Observations

- File permissions help restrict unauthorized access.
- Regular users should avoid unnecessary administrative privileges.
- Network interface information helps identify system connectivity.
- Proper file management improves system security.

## 7. Learning Outcome

Learned basic Linux navigation, file management, permissions, and network information commands.

## 8. Conclusion

This practical exercise introduced essential Linux commands and their importance in cybersecurity and system administration.
