# My Linux Learning Journal

## Introduction

I am learning Linux to build a strong foundation for a career in **DevOps and cloud computing**. Linux powers most servers and cloud environments, so mastering it is essential. This journal documents what I have learned so far, including commands, concepts, and practical exercises, along with example outputs to simulate real practice.

---

## Basic Navigation and Folders

- **Print current directory:**

```bash
pwd
```

*Output:* `/home/ubuntu`

- **Change directory:**

```bash
cd linux_learning
```

*Output:* Terminal is now inside the `linux_learning` folder

- **Create a folder:**

```bash
mkdir devops_projects
```

*Output:* Folder `devops_projects` is created

- **Create nested folders:**

```bash
mkdir -p devops_projects/linux/basics
```

*Output:* Nested folders `devops_projects/linux/basics` created

- **List files in directory:**

```bash
ls
```

*Output:* Shows folders: `devops_projects`

**Exercise Result:** Successfully created a folder hierarchy and navigated between directories without errors.

---

## Users and Permissions

- **Switch user:**

```bash
su - tosinsudo
```

*Output:* Switched to sudo user `tosinsudo`

- **Return to previous user:**

```bash
exit
```

*Output:* Back to `ubuntu` user

- **Run admin command with sudo:**

```bash
sudo apt update
```

*Output:* Successfully updated package lists

**Exercise Result:** Created a new user, assigned sudo privileges, switched users, and ran admin commands safely.

---

## File Management

- **Create a file:**

```bash
touch hello.txt
```

*Output:* Empty file `hello.txt` created

- **Edit a file:**

```bash
nano hello.txt
```

*Output:* Added text: “Hello, Linux learning!”

- **View file content:**

```bash
cat hello.txt
```

*Output:* Displays: `Hello, Linux learning!`

- **Copy, move, delete files:**

```bash
cp hello.txt copy_hello.txt
mv copy_hello.txt devops_projects/
rm hello.txt
```

*Output:* Original file deleted, copy moved successfully

**Exercise Result:** Practiced creating, editing, copying, moving, and deleting files. Learned folder organization and file manipulation.

---

## Projects and Exercises

1. **Folder Hierarchy Project**
    - Created `devops_projects/linux/basics`
    - Navigated and confirmed folder structure
    - Result: Clear understanding of folder creation and navigation
2. **User & Group Management Project**
    - Added users: `sudo adduser tosinsudo`
    - Assigned sudo privileges
    - Switched between users using `su - username`
    - Result: Learned secure user management
3. **Basic Bash Scripting**
    - Created a script `create_folder.sh`:
    
    ```bash
    #!/bin/bash
    mkdir -p projects/linux/project1
    echo "Folders created successfully"
    ```
    
    - Ran script with `bash create_folder.sh`
    - Result: Automation using Bash, folders created automatically

**Exercise Result:** Successfully completed mini-projects demonstrating Linux file, folder, and user management.

---

## Notes & Lessons Learned

- Always use `sudo` instead of logging in as root for safety
- Terminal commands can seem intimidating at first, but repeated practice builds confidence
- Documenting everything helps retain knowledge and creates a portfolio
- Switching between users and managing permissions is crucial for DevOps tasks

---

## Next Steps

- Explore **Linux networking commands**
- Learn **monitoring tools and log management**
- Advance **shell scripting skills**
- Practice **cloud integration** (AWS, EC2, VPC, etc.)

---

## Screenshots / Output
