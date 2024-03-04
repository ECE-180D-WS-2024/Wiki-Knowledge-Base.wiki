# Git Fundamentals
Word Count: 1957

## Introduction

Today, we often change the contents of our files; However, saving a change would result in losing the previous version of the file. To save the previous state, we need to make a copy of the file before the change. This approach fails as the number of changes increases since it will require tons of copies, which is a waste of memory. We need a tool to record changes in our files. Git does this job for us. This article will walk you through the fundamentals of Git starting from Git's concept to the benefits of Git and end with a small tutorial, which will teach all the basic Git operations. After reading this article, you will be able to utilize Git to work on personal or group projects more efficiently.

## The Core of Git: Version Control


We can better understand Git by learning version control. Git is based on version control, a system that records changes in one or multiple files over time. With the records, people can revisit the changes that they have made to their files, which makes a version control system such a powerful tool to use.

 

There are three types of Version Control Systems: Local, Centralized, and Distributed. As Figure 1 shows, Local Version Control Systems (LVCS) keeps a local version database that stores all file versions. However, keeping a local version database prevents people from collaborating as the changes of the file are stored locally only.  Centralized Version Control System (CVCS) becomes the solution. Like the diagram in Figure 2, it sets up a central server for everyone to access the version database.  

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/0.png" width="500">

Figure 1. Local Version Control, Source: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control


<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/1.png" width="500">

Figure 2. Centralized Version Control, Source: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

CVCS was not enough for developers as if the server is down, the development progress will greatly slow down. Distributed Version Control Systems (DVCS), emerged to solve this problem. As shown in Figure 3, DVCS allows the clients to keep a clone of the version database in addition to the central server. Therefore, even if the server is down, developers could continue the project and push all the changes to the server once it has recovered. Now the question is: which type does Git use?

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/2.png" width="500">

Figure 3. Distributed Version Control, Source: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

## What is Git?


Git is a free and open-source DVCS developed by the Linux development community in 2005 [[2]](#2). Compared to other VCS, Git handles file changes differently. Instead of storing changes for each file like Figure 4, Git stores snapshots of the file database. For efficiency purposes, Git only updates the snapshot for files that have been modified as shown in Figure 5.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/3.png" width="500">

Figure 4. Saving only changes in the project, Source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/4.png" width="500">

Figure 5. Saving snapshots of the project, Source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

Most of the operation of Git is local. There is no network latency while developers are working on their projects as they no longer need to continuously get files from the server. When there is an update on the server, the developer can easily update their local repository. The word “repository” means a place where developers keep all the codes, files, and each file's revision history [[3]](#3).  A repository (either private or public) can be shared with many developers.

Git has three main states of a file:

1. Modified: The file changed but hasn't been added to the next commit
2. Staged: The modified file gets marked and included in the next commit.
3. Committed: The marked file has been uploaded to the local repository and a new snapshot created!

These three states define the main workflow cycle of Git.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/5.png" width="500">

Figure 6. Git Workflow Cycle, Source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

In addition, most of the operations of Git only add data to the repository. The only way to lose or mess up changes is by forgetting to commit (saving file status). That implies developers can recover any history version of the file in the future. For instance, say the developers have a working program in their repository and they made some changes. Then, they found that the new program stopped working. They can always go back and recover the previous version of their program. As the example suggests, Git is also a useful debug tool. Developer can compare two different versions of their program and find what changes caused the issue. 

Git also provides an efficient development environment for people. With the stored records in the repository, developers can always keep track of the progress of their projects. Since everyone shares the same server, they always work on the same page. With that, we can finally transition to the fun part of this article: learning Git in practice. 


## How to use Git?

Windows Operating System (OS) is used in this article, most of the operations will remain the same but the path and interface might be different depending on the OS. Git can be downloaded at [https://git-scm.com/downloads](https://git-scm.com/downloads). After following the prompt, Git will be installed on the computer. Now we can use Git in any command line such as Windows Command Prompt or Git Bash. The following tutorial will use Git Bash as an example. Once 
we opened Git Bash, we can check the version of Git by simply typing `git --version` 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/6.png" width="500">

Figure 7. Git Version

The first important step is to set up Git since that allows others to know who contributed to the repository. To set up Git we can use the command `git config`. For example, `git config --list --show-origin` shows all of the current settings of the Git environment. We then can use `git config --global user.name "John Doe"`  and `git config --global user.email johndoe@example.com`  to set up the account name and email. More about the configuration can be found here: [^4]. 

With the example above, we can see that `config` has many options to use. Therefore, knowing all available options for an operation will be helpful while using Git. For getting information about a certain Git operation, we can use `git help <verb>`. For example, typing `git help config` tells us all to learn about the `config` operation.[[4]](#4)

We now have our identity set up; however, we need a Git repository to start our workflow! We can use `cd path` to a path where we want to create our repository. Note the path could be different depending on the OS. For example, it is `cd /Users/user/my_project` for Mac OS, and `cd C:/Users/user/my_project` for Windows. Within that path, we can use `git init` to create an empty new repository. We can check the repository has been created by using `ls -a`. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/7.png" width="500">

Figure 8. New Repository

We often want to work on an existing project instead of creating a new one. Therefore, we can also use `git clone` to clone an existing Git repository. For example, `git clone https://github.com/huaqiangy16/Git-Test.git`. As Figure 9 shows, we successfully cloned an existing repository named “Git-Test”. It should also show up on the local computer of our project path.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/8.png" width="500">

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/9.png" width="500">

Figure 9. Git Clone


With the repository we cloned, we can start the Git workflow. Let's create a new file in this repository called “Hello.txt”. Once we created that file, we can use `git status` to see the state of this file. Recall Git workflow has three main states: modified, staged, and committed. As Figure 10 shows, the current state of the file is modified, which shows it as an untracked file. We need to mark this file so that it will be included in the next commit. Otherwise, we won't be able to track the changes to this file. To mark this new/modified file, we can use `git add filename`, so it enters the next state. We can also add all the files we changed using the option `-A`, then we will not need to type all the filenames. Now all untracked files are added, which means their changes will be saved on the next commit. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/12.png" width="500">

Figure 10. Untracked file

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/13.png" width="500"> 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/13_1.png" width="500">

Figure 11. Marked File

For Git to save a snapshot of the files in the repository, we need one last step: commit! To save the status of a file, simply use the command `git commit filename`. On execution of the command, Git Bash will open up the default editor where we can add our commit message, which can be a short description of what we changed. We can also write a commit message with the option `-m` without using the editor. Congratulations, we just completed one cycle of Git workflow and have our first commit/version of our files! 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/14.png" width="500"> <br>

Figure 12. Commit with -m

Documenting changes without referring to them is useless, so it is important to know how to see all the records. To view all the commits, we can use the command `git log`. As Figure 13 shows, it will display a log containing all the change records along with the names of contributors. Note every commit has its unique ID, which allows developers to do all kinds of operations. For example in Figure 14, `git diff` performs a comparison between two commits and displays all the changes between them.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/15.png" width="500">

Figure 13. commit log

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/16.png" width="500">

Figure 14. git diff


Finally, all of the operations we have done so far are local. If we want to collaborate and share the changes with others, we need to send the local record to the central server. Therefore, the last two operations that will be covered in this tutorial are `git pull` and `git push`. Once we finish making changes to your local repository, we can then update the remote server (the server you cloned the repository from). To do that, simply use `git push` and the remote server will be updated. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/17.png" width="500"> <br>

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/18.png" width="500">

Figure 15. git push

If someone updated the server while we were working in our local repository like in Figure 16, We can always update your local repository with `git pull`. For example, let’s say the server made a new file called “Dog.txt”, you will see that your local repository will not have that file. Now, if you type `git pull`, you will see that your local repository will have a new “Dog.txt”. Of course, `git log` will also provide the history commit when “Dog.txt” is added. We have gone through all the basic Git operations, and we can now be able to efficiently use Git to work on our project!

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/19.png" width="500"> 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/20.png" width="500"> 

Figure 16. server added file


<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/21.png" width="500">

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/22.png" width="500">

Figure 17. Git pull


## Conclusion

Congrats! It has been a long journey before getting here. After learning the background of Git, we know that: Git provides version control to projects, so developers don’t need to create copies all over the place. Git also promises changes to projects are safely stored in repositories, so developers can view the changes they made any time they want. Git also provides an efficient development environment where people can collaborate. Finally, Git allows developers to recover any version of the project they want. In addition to the background information about Git, we also walked through a small tutorial that shows all the basic operations. Note this article didn't go in-depth on each operation and covers all the operations of gits. Hence, more details and advanced operations can be found under the additional resources section. Now we can utilize Git efficiently to work on projects and colorable with others!

## Additional Resources
- Pro Git Book: A free and detailed book on all the fundamentals of Git, it is also the main reference for this article. [https://git-scm.com/book/en/v2](https://git-scm.com/book/en/v2)
- Git Reference Manual: Contains all the information you need for every operation in Git. [https://git-scm.com/docs](https://git-scm.com/docs)
- GitHub Cheat Sheet: a handy Git operation cheat sheet. The cheat sheet is available in many different languages. CS: [https://training.github.com/](https://training.github.com/), Visual Version: [https://ndpsoftware.com/git-cheatsheet.html#loc=index](https://ndpsoftware.com/git-cheatsheet.html#loc=index);
- More links: Includes more tutorials, books, and videos on git. [https://git-scm.com/doc/ext](https://git-scm.com/doc/ext)


## References
<a name="1">[1]</a>:[ProGitBook](https://git-scm.com/book/en/v2) <br>
<a name="2">[2]</a>:[Short History of Git](https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git) <br>
<a name="3">[3]</a>:[About Repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories) <br>
<a name="4">[4]</a> [Git Set Up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
