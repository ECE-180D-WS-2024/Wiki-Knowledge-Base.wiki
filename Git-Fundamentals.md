# Git Fundamentals
Word Count: 2458

## Introduction

Managing changes in files is crucial for efficient project development. Without proper tools, saving changes can lead to loss of previous versions and a cluttered workspace. Git, a powerful version control system, solves these issues by recording changes and allowing for efficient project management. This article will guide you through Git's core concepts, its benefits, and provide a hands-on tutorial for basic Git operations. By the end, you'll be equipped to use Git for both personal and collaborative projects effectively.

## The Core of Git: Version Control

To grasp Git's functionality, understanding version control is essential. Version control systems (VCS) track changes in files over time, allowing users to revisit and manage different versions. There are three main types of VCS: Local, Centralized, and Distributed.

### Local Version Control Systems (LVCS)

Local Version Control Systems keep a local database of file versions. While this allows for version tracking, it limits collaboration as changes are stored locally. This approach is suitable for individual projects where collaboration is not required. However, as projects grow and involve more collaborators, the limitations of LVCS become evident. Managing multiple versions of files manually can lead to errors and inconsistencies. Additionally, the lack of a centralized repository means that team members cannot easily share changes, which hampers productivity and collaboration.

![Local Version Control](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/0.png)
<br> *Figure 1. Local Version Control, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)*

### Centralized Version Control Systems (CVCS)

Centralized Version Control Systems address collaboration limitations by using a central server to store version databases. This allows multiple users to access and update files from a central repository. CVCS are widely used in professional environments where collaboration and project management are critical. The central repository acts as a single source of truth, ensuring that all team members work with the latest version of the project files. However, CVCS have their drawbacks. If the central server goes down or experiences issues, the entire team can be blocked from accessing the repository, causing delays in development. Additionally, network latency can affect performance, especially for teams distributed across different geographical locations.

![Centralized Version Control](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/1.png)
<br> *Figure 2. Centralized Version Control, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)*

### Distributed Version Control Systems (DVCS)

Distributed Version Control Systems enhance collaboration by allowing each client to keep a clone of the entire version database. This way, even if the central server is down, work can continue, and updates can be synced once the server is available. DVCS, such as Git, provide significant advantages over LVCS and CVCS. Each developer has a full copy of the project history, enabling offline work and reducing dependency on the central server. This decentralization enhances robustness and allows for parallel development, where multiple features can be developed simultaneously in different branches. Merging these branches later ensures that all changes are integrated smoothly. Moreover, DVCS are well-suited for open-source projects where contributors from around the world can work independently and contribute their changes without immediate access to a central server.

![Distributed Version Control](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/2.png)
<br> *Figure 3. Distributed Version Control, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)*

## What is Git?

Git is a free, open-source DVCS developed by the Linux community in 2005 [[2]](#2). Unlike other VCS, Git manages changes by storing snapshots of the file system. Only files that have been modified are updated in these snapshots, making the process efficient. Git's unique approach to version control makes it a powerful tool for both small and large projects. By focusing on snapshots rather than file differences, Git ensures that the entire state of the project is preserved at each commit, making it easy to revert to previous states and understand the project's history.

![File Changes](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/3.png)
<br> *Figure 4. Saving only changes in the project, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)*

![Snapshots](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/4.png)
<br> *Figure 5. Saving snapshots of the project, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)*

Most Git operations are local, reducing network latency. Developers can work independently and sync with the central server when needed. The term "repository" refers to a storage location for code, files, and their revision histories [[3]](#3). Git repositories can be private or public and shared among multiple developers. This flexibility makes Git ideal for a wide range of applications, from personal projects to large-scale enterprise software development.

### Benefits of Using Git

Git offers numerous advantages that make it the preferred version control system for many developers and organizations.

#### Distributed Development

One of Git's key strengths is its support for distributed development. Each developer has a complete copy of the repository, including its entire history. This decentralization allows developers to work offline and make commits locally, reducing dependency on a central server and improving resilience against server failures. Distributed development also facilitates collaboration in open-source projects, where contributors from around the world can work independently and contribute to the project.

#### Branching and Merging

Git's branching model is highly flexible and efficient. Branches in Git are lightweight and cheap to create, allowing developers to experiment with new features, fix bugs, or work on different parts of a project simultaneously. Once the work on a branch is complete, it can be merged back into the main branch. Git's powerful merging capabilities handle conflicts effectively, ensuring that changes are integrated smoothly. This branching and merging workflow enhances productivity and supports parallel development, making Git ideal for projects of any size.

#### Performance and Efficiency

Git is designed to be fast and efficient. Most operations, such as committing changes, creating branches, and viewing history, are performed locally, resulting in low latency and quick response times. Git's snapshot-based storage model is optimized for performance, storing only the differences between file versions. This approach minimizes storage requirements and speeds up operations, even for large repositories with extensive histories.

#### Security and Integrity

Git ensures the integrity of the repository's history through cryptographic hashing. Each commit is identified by a unique SHA-1 hash, which includes information about the commit itself and its predecessors. This ensures that the history cannot be altered without invalidating subsequent commits, providing a secure and reliable version history. Git also supports signed commits and tags, allowing developers to verify the authenticity of changes and releases.

#### Open Source and Community Support

As an open-source project, Git benefits from a large and active community of developers. This community-driven development ensures that Git continues to evolve and improve, with regular updates and new features. The extensive documentation, tutorials, and resources available online make it easy for new users to learn Git and for experienced developers to deepen their knowledge. Additionally, the widespread adoption of Git means that it is well-supported by numerous tools and services, including popular platforms like GitHub, GitLab, and Bitbucket.

### Git Workflow

Git has three main states for files:

1. **Modified:** The file has changed but isn't yet staged for commit.
2. **Staged:** The modified file is marked to be included in the next commit.
3. **Committed:** The file's changes are saved in the local repository.

These states form the core of Git's workflow. When a file is modified, it enters the modified state. The developer then stages the file, indicating that it should be included in the next commit. Finally, the file is committed, and a snapshot of the project's state is saved to the repository. This workflow ensures that changes are carefully tracked and recorded, providing a clear history of the project's development.

![Git Workflow Cycle](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/5.png)
<br> *Figure 6. Git Workflow Cycle, Source: [Git-SCM](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)*

In Git, data is rarely lost because commits are snapshots of the project at different stages. Developers can revert to any previous version if needed, making Git a valuable debugging tool. By comparing different versions, developers can identify when and where issues were introduced, facilitating quick and efficient problem resolution.

### Advanced Git Features

While the basic Git workflow covers most common use cases, Git offers many advanced features that can further enhance your development process.

#### Rebasing

Rebasing is a powerful feature in Git that allows you to integrate changes from one branch into another by moving or "rebasing" the commits. This can result in a cleaner and more linear project history. Unlike merging, which creates a new commit to combine changes, rebasing rewrites the commit history, applying changes directly on top of the target branch. This can make it easier to understand the project's evolution and navigate the commit history. However, care must be taken when rebasing shared branches, as it can rewrite commits that other collaborators may depend on.

#### Stashing

Stashing allows you to temporarily save changes that are not yet ready to be committed. This is useful when you need to switch branches or perform other operations without losing your current work. The `git stash` command saves your changes and restores the working directory to a clean state, allowing you to apply the stashed changes later with `git stash apply`. This feature enhances flexibility and helps manage interruptions in your workflow.

#### Interactive Rebase

Interactive rebase provides fine-grained control over the commit history. With `git rebase -i`, you can edit, reorder, squash, or delete commits. This is useful for cleaning up the commit history before merging a feature branch, ensuring that each commit is meaningful and the history is easy to follow. Interactive rebase can also be used to split large commits into smaller ones or combine several related commits into a single commit.

#### Submodules

Git submodules allow you to include and manage external repositories within your project. This is useful for projects that depend on other libraries or components maintained in separate repositories. Submodules keep the dependencies isolated and ensure that the correct versions are used. They also allow you to update the dependencies independently of the main project, facilitating better modularity and code reuse.

## How to Use Git

### Installation and Setup

For this tutorial, we will use the Windows operating system, but most operations are similar across different OS. Download Git from [https://git-scm.com/downloads](https://git-scm.com/downloads) and follow the installation prompts. You can use Git in any command line interface, such as Git Bash or Windows Command Prompt. To check the installed Git version, type:

```bash
git --version
```

Verifying the Git installation is an important first step to ensure that Git is properly configured on your system. This command returns the installed version of Git, confirming that the installation was successful.

![Git Version](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/6.png)
<br> *Figure 7. Git Version*

Next, configure Git with your user information:

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

Configuring your user information is crucial for tracking changes. Git uses this information to attribute commits to the correct author. This step ensures that all contributions are properly credited and can be traced back to the original developer.

You can view your current configuration with:

```bash
git config --list --show-origin
```

This command lists all the configuration settings for Git, including user information, editor preferences, and other settings. Reviewing your configuration can help you verify that Git is set up correctly and troubleshoot any issues.

For detailed information on any Git command, use:

```bash
git help <command>
```

The `git help` command provides comprehensive documentation for all Git commands. This resource is invaluable for learning about specific commands, their options, and their usage. Whether you're a beginner or an experienced user, the help documentation can answer many questions and provide guidance on best practices.

### Creating and Cloning Repositories

To create a new repository, navigate to the desired directory and use:

```bash
git init
```

Initializing a repository creates a new Git repository in the specified directory. This command sets up the necessary files and structures for tracking changes in the project.

Verify the repository creation with:

```bash
ls -a
```

Listing all files, including hidden ones, confirms that the `.git` directory has been created. This directory contains all the metadata and version history for the repository.

![New Repository](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/7.png)
<br> *Figure 8. New Repository*

To clone an existing repository, use:

```bash
git clone https://github.com/huaqiangy16/Git-Test.git
```

Cloning a repository copies the entire version history and files from a remote repository to your local machine. This command is essential for collaborating on existing projects and ensuring that you have the latest version of the project files.

![Git Clone](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/8.png)
<br> *Figure 9. Git Clone*

### Git Workflow in Practice

Create a new file in the repository (e.g., `Hello.txt`). Check its status with:

```bash
git status
```

The `git status` command provides information about the current state of the repository, including modified, staged, and untracked files. This command helps developers understand what changes have been made and what actions are needed to prepare for a commit.

![Untracked File](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/12.png)
<br> *Figure 10. Untracked File*

To stage the file, use:

```bash
git add Hello.txt
```

Staging a file marks it for inclusion in the next commit. This step is crucial for ensuring that changes are recorded and can be tracked in the repository's history.

![Marked File](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/13.png)
<br> *Figure 11. Marked File*

Commit the changes with:

```bash
git commit -m "Add Hello.txt"
```

Committing changes saves a snapshot of the repository's state at that moment. The commit message provides a brief description of the changes, helping others understand the purpose of the commit.

![Commit](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/14.png)
<br> *Figure 12. Commit with -m*

View the commit history with:

```bash
git log
```

The `git log` command displays the commit history, showing all past commits, their authors, and commit messages. This history provides a detailed record of the project's development and changes.

![Commit Log](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/15.png)
<br> *Figure 13. Commit Log*

To compare changes between commits, use:

```bash
git diff
```

The `git diff` command compares changes between different commits, branches, or the working directory and the staging area. This command is useful for identifying what has changed and understanding the differences between versions.

![Git Diff](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/16.png)
<br> *Figure 14. Git Diff*

### Collaborating with Git

Push local changes to the remote repository with:

```bash
git push
```

Pushing changes updates the remote repository with commits from the local repository. This command is essential for sharing progress with collaborators and ensuring that the remote repository reflects the latest changes.

![Git Push](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/17.png)
<br> *Figure 15. Git Push*

Update your local repository with changes from the remote server using:

```bash
git pull
```

Pulling changes synchronizes the local repository with the remote repository, incorporating any updates made by other collaborators. This command ensures that all team members work with the most current version of the project files.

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