# Ubuntu Linux Command Line & Git Exam

This exam tests practical Ubuntu terminal skills, progressing from basic commands to advanced Linux administration, file permissions, Git workflows, and troubleshooting.

The emphasis is on understanding commands and solving real-world engineering problems rather than memorizing syntax.

Instructions: Write the actual terminal command for every practical question. Multiple commands are allowed unless otherwise specified. For troubleshooting questions, explain the cause and provide a solution.

Use a temporary workspace for practical testing. Do not experiment with destructive commands or permission changes on system directories or important repositories.

---
## Section A — Basic Linux commands
10 questions · 10 marks
&nbsp;

**Q1.** Display your current working directory.
```bash
pwd
```
&nbsp;
**Q2.** List all files in the current directory, including hidden files, with their permissions, sizes and ownership.

```bash
ls -la
```
&nbsp;

**Q3.** Create the following directory structure using a single command.

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── navigation/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── localization/  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;└── logs/

```bash
mkdir robot_ws robot_ws/src robot_ws/src/navigation robot_ws/src/localization robot_ws/cofig robot_ws/logs
```
&nbsp;

**Q4.** Create three empty files using a single command:

- `main.cpp`  
- `config.yaml`  
- `README.md`
```bash
touch main.cpp config.yaml README.md
```
&nbsp;

**Q5.** Copy the entire `robot_ws` directory into a directory called `backup`.
```bash
mv robot_ws/ backup/
```

&nbsp;

**Q6.** Rename `config.yaml` to `robot_config.yaml`.
```bash
mv config.yaml robot_config.yaml
```

&nbsp;

**Q7.** Display the last 20 lines of `system.log`.
```bash
tail -n 20 system.log
```
&nbsp;

**Q8.** Display the absolute path of the Python 3 executable that your shell would run.
```bash
whereis python3
```
&nbsp;

**Q9.** Write the difference between the following commands?

```bash
cd / # Returns to the root directory
cd ~ # Return to the home directory
cd .. # Return to the parent directory
cd - # Return to the previous directory
```
&nbsp;

**Q10.** Display the manual and usage information for the `chmod` command.

| Command | Description |
| :----:| :----:|
| `chmod <mode> <file>` | Change file permissions (symbolic or numeric notation) |

&nbsp;

## **Section B — Intermediate Linux commands**
10 questions · 15 marks
&nbsp;

**Q11.** Find all `.cpp` files inside your home directory, including its subdirectories.

```bash
find . -name "*.cpp"
```

&nbsp;

**Q12.** Search recursively for the word `ERROR` inside all `.log` files in a directory, ignoring case.
```bash
grep -rn --include="*.log" "ERROR" path/to/directory
```
&nbsp;

**Q13.** Count the number of lines containing `WARNING` in `robot.log`.


```bash
#AI-Fixed
grep -c "WARNING" robot.log
```

&nbsp;

**Q14.** Explain the difference between:

```bash
echo "Robot started" > robot.log (This overwrites the content of the file)`
echo "Robot started" >> robot.log (This keeps the original content and adds “Robot started”)
```
&nbsp;

**Q15.** Execute a command and save its standard output and standard error into two separate files.

```
python3 navigation.py
```

Expected output files:

`output.log` and `errors.log`

```bash
#Standard Output
python3 navigation.py >> output.log

#Standard Error
python3 navigation.py 2>> errors.log
```

**Q18.** Display the available disk space and the total size of the `robot_ws` directory in human-readable format.

```bash
df -h robot_ws/
```
&nbsp;

**Q19.** Compress the `robot_ws` directory into `robot_backup.tar.gz`, then write the command to extract it.

```bash
tar -czvf robot.tar.gz robot_ws
tar -xvf robot.tar.gz
```

&nbsp;

**Q20.** Explain the purpose of each symbol and give an example.

| Symbol | Purpose |
| :----: | :----: |
| \` | \` |
| `&&` | Run cmd2 conditionally if cmd1 succeeds |
| \` | \` |
| `&` | Running Commands In Backgrounds |
| `*` | Globbing |
| `$` | Could be used for Positional Arguments |

&nbsp;

## Section C — Advanced Linux commands

10 questions · 20 marks

**Q21. Finding large files**

Find all regular files larger than 500 MB inside `/home` and display their paths without displaying permission-denied errors.

```bash
find ~ -type f -size +500M
```

&nbsp;

**Q22. Advanced filtering**

You have the following file, `robots.txt`:

```
robot1,active,80
robot2,inactive,30
robot3,active,95
robot4,active,65
robot5,inactive,20
```

Using terminal commands, display only the names of active robots whose battery level is greater than 70\.

```bash
mawk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt
```



Expected output:

```
robot1
robot3
```

&nbsp;

**Q25. Symbolic and hard links**

Consider:

```
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

Which links will still work after deleting the original file? Explain why and describe the relationship between links and inodes.

**Answer:** `hardlink.txt`

* **Why:** A hard link points directly to the underlying **inode** (the actual data on the disk), meaning the file's content remains accessible as long as at least one hard link exists. In contrast, a symbolic link (`symlink.txt -> original.txt`) only points to the original filename path; once `original.txt` is deleted, the symlink becomes broken (dangling).
* **Relationship between links and inodes:** An **inode** (index node) is a data structure that stores a file's metadata (such as permissions, ownership, timestamps, and pointers to the actual data blocks on disk), rather than its filename. A **hard link** is simply a directory entry that maps a human-readable filename directly to an inode number.

&nbsp;

**Q26. Network troubleshooting**

A ROS 2 application cannot communicate with another computer on the same network.

Write commands to check the local IP address, network interfaces, remote host connectivity, routing table and listening TCP/UDP ports.

**A26.**

&nbsp;

**Q27. Find and delete**

Write a command to find all `.log` files older than seven days inside `~/robot_ws/logs`.

First display the matching files, then write a separate command to delete them.

**Q28. System resources**

Your Ubuntu computer becomes extremely slow while running Gazebo.

Write commands to identify:

- CPU consumption per process.  
- RAM consumption per process.  
- Available memory.  
- GPU utilization (NVIDIA).  
- Disk usage.  
- The five processes consuming the most memory.

> [TIP]
> **Note:** The commands for available memory, disk usage, and top 5 memory-consuming processes were answered using AI.

```bash
# CPU and RAM consumption per process (also shows available memory in the header)
top

# Available memory (human-readable format)
free -h

# GPU utilization (NVIDIA)
nvtop        # Interactive GPU monitor (if installed)

# Disk usage
df -h

# The five processes consuming the most memory
ps aux --sort=-%mem | head -n 6
```

&nbsp;

**Q29. Bash scripting**

Write a Bash script that checks whether a directory called `robot_ws` exists in the current working directory.

If it exists, create a compressed backup containing the current date in its filename. Otherwise, print an error message and return a nonzero exit status.

**A29.**

```

```

&nbsp;

**Q30. Command analysis**

Explain every component of this command and its final output:

```
ps aux | sort -nrk 3 | head -n 5
```

How would you modify it to sort by memory usage instead of CPU usage?

### A30: Command Pipeline Breakdown

This is a **command pipeline** (`ps aux | sort -nrk 3 | head -n 5`), where the standard output (`stdout`) of each command is passed as standard input (`stdin`) to the next command via the pipe (`|`) operator.

* **`ps aux`**: Lists all running processes:
  * `a`: Shows processes for all users.
  * `u`: Displays a detailed, user-oriented format (including `%CPU` and `%MEM` columns).
  * `x`: Includes processes not attached to a terminal (TTY).
* **`sort -nrk 3`**: Sorts the output numerically (`-n`) in reverse/descending order (`-r`) based on the 3rd column (`-k 3`), which corresponds to **CPU usage (`%CPU`)**.
* **`head -n 5`**: Displays only the first 5 lines (the top 5 resource-consuming processes).

> **Tip:** To sort by **memory usage (`%MEM`)** instead, replace `sort -nrk 3` with **`sort -nrk 4`** (targeting the 4th column).

&nbsp;


## **Section D — Linux permissions and ownership**

Very hard

10 questions · 25 marks

**Q31. Understanding permissions**

You execute `ls -l` and obtain:

\-rwxr-x---

### Owner:

# **rwx**

**Value \= `7`**

### Group

# **r-x**

**Value \= `5`**

### Others

# **\---**

**Value \= `0`**

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?

* **Owner (`Ahmed`):** `rwx` (`7`) — Has **read**, **write**, and **execute** permissions.

b. Can a member of the `robotics` group modify the file?

* **Group (`Robotics`):** `r-x` (`5`) — Has **read** and **execute** permissions only. Members of the `Robotics` group cannot modify (write to) the file.

c. Can another user outside the group execute it?

* **Others:** `---` (`0`) — Have **no permissions** (cannot read, write, or execute the file).

d. What is the numerical representation of these permissions?

* **Numerical Representation:** `750`

&nbsp;


**Q32. Permission conversion**

Complete the following table.

| Numeric permission | Symbolic permission |
| :----:| :----:|
| `755` | rwxr-xr-x |
| `644` | rw-r--r-- |
| `700` | rwx------ |
| `640` | rw-r----- |
| 770 | `rwxrwx---` |
| 640 | `rw-r-----` |
| 555 | `r-xr-xr-x` |
| 600 | `rw-------` |

&nbsp;

**Q33. Setting specific permissions**

A file called `controller.py` must have the following permissions:

| User | Read | Write | Execute |
| :----: | :----: | :----: | :----: |
| Owner | Yes | Yes | Yes |
| Group | Yes | No | Yes |
| Others | Yes | No | No |

Write two commands to achieve this:

a. Using numerical permissions.
```bash
chmod 755 controller.py
```


b. Using symbolic permissions.

```bash
chmod u+rwx,go+rx controller.py
```

&nbsp;

**Q34. Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.

```bash
chmod u+x file
```



b. Remove read permission from others.

```bash
chmod o-r file
```

c. Add write permission to the group.

```bash
chmod g+w file
```

d. What is the final numerical permission after all three operations?
```bash
705
```
&nbsp;





**Q35. Ownership and groups**

A directory has the following ownership:

```
drwxr-x--- root root robot_ws
```

You have a user called `developer` and a group called `robotics`.

Write commands to:

a. Change the owner to `developer`.

```bash
sudo chown developer controller.py
```

b. Change the group to `robotics`.

```bash
sudo chown :robotics controller.py
```

c. Apply ownership changes recursively.

```bash
sudo chown -R developer robot_ws
```

d. Add `developer` to the `robotics` group without removing existing group memberships.

```bash
sudo usermod -a -G robotics developer
```

e. Verify that the user belongs to the group.

```bash
id -nG developer
```

&nbsp;

**Q36. Directory permissions**

Consider the following directory:

```
drwxr--r-- ahmed robotics workspace
```

A member of the `robotics` group attempts to execute:

```
cd workspace
```

They receive:

```
Permission denied
```

Explain why this happens even though they have read permission.

Explain what read, write and execute permissions mean for a directory compared with a regular file.

**Answer**

* **Effect of Missing Execute (`x`) Permission:** Having only **read (`r`)** permission without **execute (`x`)** permission on a directory allows a user to list its filenames (e.g., with `ls`), but prevents them from entering the directory (`cd`) or accessing its files and metadata.
* **Recursive Permissions (`chmod -R`):** Applying permissions recursively modifies not only the target directory itself, but also **all subdirectories and files** contained inside it.

&nbsp;

**Q37. Recursive permission challenge**

You have the following project:

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── main.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── controller.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── params.yaml  
&nbsp;&nbsp;&nbsp;&nbsp;└── scripts/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── start.sh  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── stop.sh

Configure permissions according to these requirements:

| Type | Required permission |
| :----: | :----: |
| All directories | `755` |
| Regular non-script files | `644` |
| Shell scripts | `755` |

Write commands that work regardless of how many nested directories or files exist.

All Directories:

```bash
sudo chmod -R u+rwx,go+rx robot_ws/
```
Non-script files (config):

```bash
sudo chmod -R u+rw,go+r robot_ws/config
```
Shell Scripts:

```bash
sudo chmod -R u+rwx,go+rx robot_ws/scripts
```

Why would the following command be inappropriate?

```
chmod -R 755 robot_ws
```
> [TIP]
> **Note:** This answer was generated using AI.

> **Answer:**`chmod -R 755 robot_ws` is inappropriate because it sets every file and folder to 755, giving execute (+x) permissions to regular non-script files that should be 644.

&nbsp;


**Q38. Understanding umask**

A user executes:

```
umask 027
touch test.txt
mkdir test_dir
```

Assuming normal file creation modes and no inherited ACLs:

a. What is the permission of `test.txt`?

* `\-rw-r-----`

b. What is the permission of `test_dir`?

* `drwxr-x---`

c. Why are the permissions different?

### `umask` (User File-Creation Mode Mask)

`umask` sets the default permissions for newly created files and directories by **masking out (turning off)** specific permission bits from the system's base permissions.

* **How it works:** Rather than simple arithmetic subtraction (which breaks when a mask digit is larger than the base digit), `umask` performs a **bitwise AND NOT** operation (`Base & ~Mask`) to strip away the specified bits:
  * **`0`** in the mask leaves the base permission unchanged.
  * **`2`** removes **write (`w`)** permission.
  * **`7`** removes **read (`r`)**, **write (`w`)**, and **execute (`x`)** permissions (clamping to `0`, not `-1`).

#### Example (with `umask 027` on a new file)
* **System Base Permissions (Files):** `666` (`rw-rw-rw-`)
* **Designated `umask`:** `027` (`----w-rwx`)
* **Resulting Permissions:** **`640`** (`rw-r-----`)
  * **Owner:** `6` (`rw-`) — nothing masked (`0`)
  * **Group:** `4` (`r--`) — write bit (`2`) masked out from `6`
  * **Others:** `0` (`---`) — all bits (`7`) masked out from `6` *(clamped at `0`)*


d. How would you configure the default permissions so that only the owner has access?

```bash
umask 077
```

&nbsp;

**Q39. Special permissions**

Explain the following special Linux permissions:

| Permission | Numeric value | Purpose |
| :----: | :----: | :----: |
| SUID | `4000` | To execute a file with the permissions of the file owner rather than the user who launched it. |
| SGID | `2000` | When the SGID bit is set on a directory, any files created within that directory will inherit the group ownership of the directory, not the primary group of the user who created the file. |
| Sticky bit | `1000` | The Sticky Bit is a permission that is set on a directory and prevents a user from deleting or renaming files in that directory unless they are the owner of the file or the directory.|

Then explain these permission outputs:

```
#User Ownership
-rwsr-xr-x

#Group Ownership
drwxrwsr-x

#Sticky bit to prevent removing or renaming files for any user other than the owner.
drwxrwxrwt
```

Why does `/tmp` normally have the sticky bit enabled?
* **Answer:** Because users can create but can’t delete files from this directory.

&nbsp;

**Q40. Shared engineering workspace**

You are managing a robotics engineering team.

There are three users:

`ahmed`, `omar`, `sara`

Create a shared directory:

```
/opt/robot_project
```

Requirements:

- All three users belong to the `robotics` group.  
- All three can read, create and modify ordinary shared project files.  
- Other users cannot access the directory.  
- Newly created files inherit the `robotics` group.  
- Newly created ordinary files are group-writable by default.  
- New subdirectories remain accessible to the team.

Write all required administration commands. Consider ownership, SGID and default ACLs.

```bash
# 1. Create the robotics group
sudo groupadd robotics

# 2. Create the users (Your original commands)
sudo useradd ahmed && sudo useradd omar && sudo useradd sara

# 3. Add users to the robotics group (Your original commands)
sudo usermod -g robotics ahmed && sudo usermod -g robotics omar && sudo usermod -g robotics sara

# 4. Create the target project directory [AI: Added]
sudo mkdir -p /opt/robot_project

# 5. Set group ownership
sudo chown -R :robotics /opt/robot_project

# 6. Set group permissions & block others
sudo chmod -R g+rwx /opt/robot_project
sudo chmod -R o-rwx /opt/robot_project

# 7. Set SGID bit so new files inherit the robotics group [AI: Added]
sudo chmod g+s /opt/robot_project

# 8. Set Default ACLs so new files are group-writable & subdirectories stay accessible [AI: Added]
sudo setfacl -d -m g:robotics:rwx /opt/robot_project
sudo setfacl -d -m o::--- /opt/robot_project
```

&nbsp;

## **Section E — Git and real-world troubleshooting**

**Q41. Git fundamentals**

Explain the differences between the following four areas.

**Working directory**

Which Git command?

```bash
git status
```

**Staging area**

Which Git command?
```bash
git add
```
**Local repository**

Which Git command?
```bash
`git init`
```
**Remote repository**

Write the commands required to transfer changes from the working directory to the remote repository.
```bash
git add .
git commit -m "message"
git push origin main
```
&nbsp;

**Q42. Git repository setup**

You have an existing project in `~/robot_ws`.

Write commands to:

a. Initialize a Git repository.

```bash
git init
```

b. Configure your Git username and email.

```bash
git config \--global user.name 'abdulkerimsipahi'
git config \--global user.email '[kareemtab@gmail.com](mailto:kareemtab@gmail.com)'
```

c. Stage all files.

```bash
git add .
```

d. Create your first commit
```bash
git commit \-m "This commit uploads all files and directories from the 1st exam in the robotics class"
```
e. Rename the current branch to `main`.
```bash
git branch \-m main
```
f. Connect it to a remote GitHub repository.
```bash
git remote add origin https\://github.com/abdulkerimsipahi/robotics\_class.git
```
g. Push the branch and configure upstream tracking.
```bash
git push \-u origin main
```
&nbsp;

**Q43. Branch management**

Your repository contains a `main` branch.

Create a new branch called `feature/localization`, switch to it, commit your changes, push it to GitHub and then merge it into `main` locally.

Finally, delete the local feature branch.

### Git Branching, Pushing, and Local Merge Workflow

```bash
# 1. Create a new branch named 'feature/localization' and switch to it immediately
git switch -c feature/localization

# 2. Navigate to the 'src' directory and create a new empty file named 'test.py'
cd src
touch test.py

# 3. Stage all changes in the current directory and commit them with a descriptive message
git add .
git commit -m "Add test.py for localization feature"

# 4. Push the new branch to GitHub ('origin') and set it to track the remote branch (-u)
git push -u origin feature/localization

# 5. Switch back to the 'main' branch locally
git switch main

# 6. Merge the changes from 'feature/localization' into 'main'
git merge feature/localization

# 7. Delete the local 'feature/localization' branch now that it has been merged
git branch -d feature/localization
```

&nbsp;


**Q44. Git merge conflicts**

Two engineers modify the same line in `controller.cpp`.

Git produces:

```
<<<<<<< HEAD
double max_speed = 1.0;
=======
double max_speed = 2.0;
>>>>>>> feature/navigation
```

Explain:

a. What happened?

- The same line was modified differentely from the two engineers.

b. What does `HEAD` represent here?

- HEAD represents your version of the change.

c. How do you resolve the conflict if the correct value is `1.5`?
```cpp
#Delete the marked lines and replace with the agreed-upon value
double max_speed = 1.5; 
```
```bash
#Stage
git add controller.cpp

#Commit
git commit -m "Resolve merge conflict in controller.cpp by setting max_speed to 1.5"
```

&nbsp;

**Q45. Git reset and revert**

Consider the following commit history:

Explain what happens to the commit history, staging area and working directory when executing each command independently:

| Command | Description |
| :---: | :---: |
| `git reset --soft HEAD~1` | Does not reset the index file or working tree, but resets `HEAD` to commit |
| `git reset --mixed HEAD~1` | Resets the index but not the working tree and reports what has not been updated |
| `git reset --hard HEAD~1` | Resets the index and working tree. Any changes to tracked files in the working tree since commit are discarded |
| `git revert HEAD` | Reverses the changes by applying an opposing commit to the last commit |


Which approach is preferable when commit D has already been pushed to a shared branch? Why?

* **Answer:** git revert is much preferred because it keeps preservs the history of all the commits, keeping the branch linear and safe for collaborators.

&nbsp;

**Q47. Git merge vs rebase**

Consider the following commit history:

Draw the resulting commit history for each scenario independently, starting from the diagram above.

Scenario A:

```
git switch main
git merge feature
```

Scenario B:

```
git switch feature
git rebase main
```

Explain which approach rewrites commit history and why rebasing a shared branch can cause problems.

**Answer:**
- **Rewrites Commit History:** `git rebase` alters the project timeline by replaying the entire feature branch on top of the `main` branch’s latest commit.
- **Higher Conflict Risk:** Because it sequentially applies each commit onto a new base, it is more prone to generating merge conflicts.
