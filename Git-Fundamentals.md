# Git Fundamentals

## Introduction

Throughout the entire history of humans, people tend to keep records of the changes around the world. Just like the world is changing every day, we often change the contents of our files until we finish a project. Whenever we save a change to a file, we would either use the previous version of the file or need to save a copy of the previous version. However, if we need to make a lot of changes, making tons of copies is a waste of memory. Thus, we need some kind of tool to record the changes in our file for us. Git is exactly the tool that does this job for us. This article will walk you through the fundamentals of Git starting from Git's concept to the benefits of Git and end with a small tutorial, which will teach all the basic Git operations. After finishing reading this article, you will be able to utilize Git to work on personal or group projects more efficiently.

## The Core of Git: Version Control


Before we get into Git, learning the concept behind it would offer a better understanding of Git. Version control is the core concept that Git is based on. It is a system that records changes in one or multiple files over time. With that record, people can revisit the changes that they have made to their files, which makes a version control system such a powerful tool to use.

 

There are three types of Version Control Systems: Local, Centralized, and Distributed. Local Version Control Systems (LVCS) keeps a local version database that stores all file versions.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/0.png" width="500">

Figure 1. Local Version Control, Source: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

However, keeping a local version database prevents people from collaborating as the changes of the file are stored locally only. Centralized Version Control System (CVCS) becomes the solution as it sets up a central server for everyone to access the version database. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/1.png" width="500">

Figure 2. Centralized Version Control, Source: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

As you might have guessed, CVCS was not enough for developers as if the server is down, the development progress will greatly slow down. Thus, the last type of Version Control System, Distributed Version Control Systems (DVCS), emerged. In addition to the central server, DVCS allows the clients to keep a clone of the version database. Therefore, even if the server is down, developers could continue the project and push all the changes to the server once it has recovered. As you will see, Git is a distributed version control system.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/2.png" width="500">

Figure 3. Distributed Version Control, Source: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control

## What is Git?


Git is a free and open-source distributed version control system developed by the Linux development community in 2005 [[2]](#2). Compared to other VCS, Git handles file changes differently. Instead of storing changes for each file, Git stores a snapshot of the whole file database whenever the developers save a state of their files. For efficiency purposes, Git only stores files that have been modified.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/3.png" width="500">

Figure 4. Saving only changes in the project, Source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/4.png" width="500">

Figure 5. Saving snapshots of the project, Source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

Besides that, most of the operation of Git is local. That means there is no network latency while developers are working on their project since everyone has a clone of the repository and there is no need to keep getting files from the server unless there is an update. Even if there is an update, it is not a problem as we will see later that people can easily update their local repository through a basic operation. One thing that is worth mentioning here is the word “repository” simply means a place where developers keep all the codes, files, and each file's revision history [[3]](#3).  A repository is just like a project folder or database that can be shared with many developers and it can be either private or public. 

Git has three main states of your file:

1. Modified: you changed your file but haven’t committed it to your repository.
2. Staged: you marked the modified file that you will be committed to your repository.
3. Committed: your marked file has been uploaded to your local repository and you have created a new version of your file!

These three states define the main workflow cycle of Git, and we will learn the actual operations on how to perform them in the tutorial below.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/5.png" width="500">

Figure 6. Git Workflow Cycle, Source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

In addition, most of the operations of Git only add data to the repository. That means the only way that you would lose or mess up changes is to forget to commit (saving file status). Once you commit to a Git repository, it will be difficult to lose it. Therefore, you can do whatever you want with your files since Git allows you to store the status of your file and recover any history status of the file in the future. This is a very powerful characteristic of Git. For instance, if you committed a working version of your program to a repository, then you made some changes to that and it stopped working. You can always go back to the previous version of your program. In addition, even if your co-developer messes up, you can still recover from a working program. One suggestion is that you should never commit a non-working program to your repository. That might lead to confusion for others or yourself in the future as to why there is a non-working version sitting on the repository. With that, we can finally transition to the fun part of this article: learning Git in practice. 

## How to use Git?


Note this article goes through the basic operations of Git, if you want to learn some advanced operations, please refer to the Pro Git Book. Also note that Windows Operating System is used in this article, if you have a different OS, most of the operation will be the same but the paths and interface might be different. Now, with all of the background information about Git, let’s get our hands dirty and try to learn Git through practice. If you don't have Git on your computer already, you can download it at [https://git-scm.com/downloads](https://git-scm.com/downloads). After following the prompt, now you should have Git installed on your computer. Now you should be able to use Git in any command line such as Windows Command Prompt or Git Bash. The following tutorial will use Git Bash as an example. Once you installed Git and opened Git Bash, you can check the version of Git by simply typing `git --version` 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/6.png" width="500">

Figure 7. Git Version

To set up your Git you can use the command `git config`. For example, `git config --list --show-origin` shows all of the current settings of your Git environment,  `git config --global user.name "John Doe"`  and `git config --global user.email johndoe@example.com`  can set up your identity. You can read more about the configuration here [^4]. For getting information about a certain Git operation, you can use `git help <verb>`. For example, what the `config` operation does by typing `git help config`. It will send you to the manual page of that operation. [[4]](#4)

Now, the first thing you should do in working on a project is to create a Git repository or clone an existing Git repository from elsewhere. First, use `cd path` and go to the path that you want to work on the project. Note the path could be different for different OS. For example, it is `cd /Users/user/my_project` for Mac OS, and `cd C:/Users/user/my_project` for Windows. As you can see in Figure 7, the current path we are using is `~/Desktop/test`. Once you get to the path you want to work on your project, use `git init` to create an empty new repository. You can use `ls -a` to see that the repository has been created and the default branch is called “master” meaning this is the main branch.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/7.png" width="500">

Figure 8. New Repository

You can delete the newly created repository using `rm -rf .git`, which will forcibly remove everything in that repository. Therefore, you shouldn’t do this unless you know what you doing.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/8.png" width="500">

Figure 9. Removing Repository

Other than creating an empty repository, you can also clone an existing Git repository. You can use the command `git clone` to do this. For example, 

 `git clone https://github.com/huaqiangy16/Git-Test.git`

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/9.png" width="500">

Figure 10. Git Clone

As you can see, we successfully cloned an existing repository named “Git-Test”. You can also `cd` into that repository to see what files are in there. It should also show up in your local computer as a folder in your path.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/10.png" width="500">

Figure 11. Repository Files

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/11.png" width="500">

Figure 12. Local Folder

Now, we can create a new file in this repository called “Hello.txt”. Once we created that file, we can use `git status` to see the state of this file as we mentioned in this article earlier. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/12.png" width="500">

Figure 13. Untracked file

As we can see, the current state of the file is modified, which shows it as an unracked file. To mark this new/modified file, you can use `git add filename`, so it enters the next state. You can also add all the files you changed using the option `-A`, then you will not need to type all the filenames.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/13.png" width="500">

Figure 14. Marked File

After that, we can finally commit to our repository and have the first version of our file! To save the status of a file, simply use the command `commit filename`. Once you type that, Git Bash will open up the default editor where you can add your commit message.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/14.png" width="500"> <br>

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/15.png" width="500"> <br>

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/16.png" width="500">

Figure 15. First Commit

If you don’t want a text editor to pop up, you can also use the option `-m` to save a commit message. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/17.png" width="500">

Figure 16. Commit with -m

To view all the commits that you made to the repository, you can use the command `git log`, which will show all the commits you or others made and their names.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/18.png" width="500">

Figure 17. Git Log

Now, try to add some contents to the file and use `git status` again. You will see:

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/19.png" width="500">

Figure 18. Changed file

Thus, to save the change you made, you need to `add` and `commit` the file again to save the version of the file to the repository. Before you `add` and `commit`, you can also use the command `git diff` to compare the current working directory with your previous committed repository:

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/20.png" width="500">

Figure 19. Git Diff

If you read closely on the log that `git log` prints, you will find that each commit has a commit number. That can be combined with `git diff`, which will show you the difference between two commits which can be very helpful in finding mistakes.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/21.png" width="500">

Figure 20. Git Diff Commits

Finally, the last two operations that will be covered in this tutorial are `git pull` and `git push`. Once you finish making changes to your local repository, you must want to update the remote server (the server you cloned the repository from). To do that, simply use `git push` and the remote server will be updated. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/22.png" width="500"> <br>

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/23.png" width="500">

Figure 20. git push

If the server added/made some changes while you were working on your local repository. You can always update your local repository with `git pull`. For example, let’s say the server made a new file called “Dog.txt”, you will see that your local repository will not have that file. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/24.png" width="500"> <br>

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/25.png" width="500">

Figure 21. server added file

Now, if you type `git pull`, you will see that your local repository will have a new “Dog.txt”. Of course, `git log` will also provide the history commit when “Dog.txt” is added.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/26.png" width="500">

Figure 22. Git pull

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/SteveI/27.png" width="500">

Figure 23. Server Commit

Now, that you have learned the basic Git operations, and should be able to efficiently use Git to work on your project. Note that this article didn’t go in-depth for each command, so feel free to visit Git’s website, [https://git-scm.com/](https://git-scm.com/). There are a bunch more useful commands such as `git branch` and `git merge` on that website.

## Additional Resources


If you like to explore more on Git, here are some useful resources:

- Pro Git Book: A free and detailed book on all the fundamentals of Git, it is also the main reference for this article. [https://git-scm.com/book/en/v2](https://git-scm.com/book/en/v2)
- Git Reference Manual: Contains all the information you need for every operation in Git. [https://git-scm.com/docs](https://git-scm.com/docs)
- GitHub Cheat Sheet: a handy Git operation cheat sheet. The cheat sheet is available in many different languages. CS: [https://training.github.com/](https://training.github.com/), Visual Version: [https://ndpsoftware.com/git-cheatsheet.html#loc=index](https://ndpsoftware.com/git-cheatsheet.html#loc=index);
- More links: Includes more tutorials, books, and videos on git. [https://git-scm.com/doc/ext](https://git-scm.com/doc/ext)

## Conclusion


Congrats! It has been a long journey before getting here. After learning the background of Git, you must know why people like to use it: 

1. Git provides version control to projects, so developers don’t need to create copies all over the place
2. Git promises changes to projects are safely stored in repositories, so developers can view the changes they made any time they want.
3. Git allows developers to recover any version of the project they want

In addition to the background information about Git, you also walked through a small tutorial that shows all the basic operations you should know to use Git. Therefore, you should now be able to utilize git to work on personal or group projects more efficiently. 

## References:
<a name="1">[1]</a>:[ProGitBook](https://git-scm.com/book/en/v2) <br>
<a name="2">[2]</a>:[Short History of Git](https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git) <br>
<a name="3">[3]</a>:[About Repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories) <br>
<a name="4">[4]</a> [Git Set Up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)