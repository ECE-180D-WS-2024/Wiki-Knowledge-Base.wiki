# Git Fundamentals
Word Count: 1957

## Introduction

Managing changes in files is crucial for efficient project development. Without proper tools, saving changes can lead to loss of previous versions and a cluttered workspace. Git, a powerful version control system, solves these issues by recording changes and allowing for efficient project management. This article will guide you through Git's core concepts, its benefits, and provide a hands-on tutorial for basic Git operations. By the end, you'll be equipped to use Git for both personal and collaborative projects effectively.

## The Core of Git: Version Control

To grasp Git's functionality, understanding version control is essential. Version control systems (VCS) track changes in files over time, allowing users to revisit and manage different versions. There are three main types of VCS: Local, Centralized, and Distributed.

### Local Version Control Systems (LVCS)

Local Version Control Systems keep a local database of file versions. While this allows for version tracking, it limits collaboration as changes are stored locally.

![Local Version Control](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/0.png)
<br> *Figure 1. Local Version Control, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)*

### Centralized Version Control Systems (CVCS)

Centralized Version Control Systems address collaboration limitations by using a central server to store version databases. This allows multiple users to access and update files from a central repository.

![Centralized Version Control](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/1.png)
<br> *Figure 2. Centralized Version Control, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)*

### Distributed Version Control Systems (DVCS)

Distributed Version Control Systems enhance collaboration by allowing each client to keep a clone of the entire version database. This way, even if the central server is down, work can continue, and updates can be synced once the server is available.

![Distributed Version Control](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/2.png)
<br> *Figure 3. Distributed Version Control, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)*

## What is Git?

Git is a free, open-source DVCS developed by the Linux community in 2005 [[2]](#2). Unlike other VCS, Git manages changes by storing snapshots of the file system. Only files that have been modified are updated in these snapshots, making the process efficient.

![File Changes](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/3.png)
<br> *Figure 4. Saving only changes in the project, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)*

![Snapshots](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/4.png)
<br> *Figure 5. Saving snapshots of the project, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)*

Most Git operations are local, reducing network latency. Developers can work independently and sync with the central server when needed. The term "repository" refers to a storage location for code, files, and their revision histories [[3]](#3). Git repositories can be private or public and shared among multiple developers.

### Git Workflow

Git has three main states for files:

1. **Modified:** The file has changed but isn't yet staged for commit.
2. **Staged:** The modified file is marked to be included in the next commit.
3. **Committed:** The file's changes are saved in the local repository.

![Git Workflow Cycle](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/5.png)
<br> *Figure 6. Git Workflow Cycle, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)*

In Git, data is rarely lost because commits are snapshots of the project at different stages. Developers can revert to any previous version if needed, making Git a valuable debugging tool.

## How to Use Git

### Installation and Setup

For this tutorial, we will use the Windows operating system, but most operations are similar across different OS. Download Git from [https://git-scm.com/downloads](https://git-scm.com/downloads) and follow the installation prompts. You can use Git in any command line interface, such as Git Bash or Windows Command Prompt. To check the installed Git version, type:

```bash 
git --version
``` 

![Git Version](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/6.png)
<br> *Figure 7. Git Version*

Next, configure Git with your user information:

```bash 
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
``` 

You can view your current configuration with:

```bash 
git config --list --show-origin
``` 

For detailed information on any Git command, use:

```bash 
git help <command>
``` 

### Creating and Cloning Repositories

To create a new repository, navigate to the desired directory and use:

```bash 
git init
``` 

Verify the repository creation with:

```bash 
ls -a
``` 

![New Repository](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/7.png)
<br> *Figure 8. New Repository*

To clone an existing repository, use:

```bash 
git clone https://github.com/huaqiangy16/Git-Test.git
``` 

![Git Clone](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/8.png)
<br> *Figure 9. Git Clone*

### Git Workflow in Practice

Create a new file in the repository (e.g., `Hello.txt`). Check its status with:

```bash 
git status
``` 

![Untracked File](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/12.png)
<br> *Figure 10. Untracked File*

To stage the file, use:

```bash 
git add Hello.txt
``` 

![Marked File](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/13.png)
<br> *Figure 11. Marked File*

Commit the changes with:

```bash 
git commit -m "Add Hello.txt"
``` 

![Commit](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/14.png)
<br> *Figure 12. Commit with -m*

View the commit history with:

```bash 
git log
``` 

![Commit Log](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/15.png)
<br> *Figure 13. Commit Log*

To compare changes between commits, use:

```bash 
git diff
``` 

![Git Diff](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/16.png)
<br> *Figure 14. Git Diff*

### Collaborating with Git

Push local changes to the remote repository with:

```bash 
git push
``` 

![Git Push](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/17.png)
<br> *Figure 15. Git Push*

Update your local repository with changes from the remote server using:

```bash 
git pull
``` 

![Git Pull](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/19.png)
<br> *Figure 16. Git Pull*

## Conclusion

Congratulations! You've completed a journey through Git fundamentals. Git provides robust version control, efficient project management, and a collaborative development environment. This tutorial covered the basics, but Git's capabilities extend far beyond. For more in-depth knowledge and advanced operations, refer to the additional resources listed below. With these skills, you're now ready to utilize Git for your projects and collaborate effectively with others.

## Additional Resources
- [Pro Git Book](https://git-scm.com/book/en/v2): A free and detailed book on all the fundamentals of Git.
- [Git Reference Manual](https://git-scm.com/docs): Contains comprehensive information on every Git operation.
- [GitHub Cheat Sheet](https://training.github.com/): A handy Git operation cheat sheet.
- [Visual Git Cheat Sheet](https://ndpsoftware.com/git-cheatsheet.html#loc=index): An interactive Git cheat sheet.
- [More Git Resources](https://git-scm.com/doc/ext): Includes additional tutorials, books, and videos on Git.

## References
<a name="1">[1]</a>: [ProGitBook](https://git-scm.com/book/en/v2) <br>
<a name="2">[2]</a>: [Short History of Git](https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git) <br>
<a name="3">[3]</a>: [About Repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories) <br>
<a name="4">[4]</a>: [Git Set Up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)