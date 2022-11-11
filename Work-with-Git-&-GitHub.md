## Git & GitHub

* [Download GIT and start working](#download-git-and-start-working)
* [Configure user information for all local repositories](#configure-tooling)
* [Set a new remote](#set-a-new-remote)
* [Create new local repositories](#create-new-local-repositories)
* [Update the local repository from remote](#update-the-local-repository-from-remote)
* [Branching a repository](#branching-a-repository)
* [Commit and push](#commit-and-push)
* [Refactor file names](#refactor-file-names)
* [Remove folder from GitHub](#remove-folder-from-GitHub)
* [Solving errors](#solving-errors)

---

## Download GIT and start working:

* _Create an account on **https://github.com/**, if you don't have one_

* _Create a new repository on GitHub_

* To check if you have git on your computer, open a terminal window and type `git` or `git --version`.

* If you don't have one, download it from **https://git-scm.com/downloads**, then install it.

* To update Git to latest version via terminal: `git clone https://github.com/git/git`

* Use terminal (cmd, bash, or shell) on your computer to work with Git.

   * ❗For first time using Git **configure user information (GitHub credentials) for all local repositories:**

       `git config` or `$ git config --list` lets your know configuration variables
        
       ```
       git config --global user.name "[name]" 
       git config --global user.email "[email address]" - sets name/email user information
       ```
   * `git --help` - common Git commands used in various situations.

   * `git help <command>` or `git help <concept>` - to read about a specific subcommand or concept in documentation.

   * `dir` (Windows),  `ls` (MAC) - list of folders.

   * `cd "your project"`  takes you to your project folder:

      * `cd\` takes you to the **top directory** `C:\>`

      * `cd..` takes you one **folder up**

      * `cd directory`,  `cd next/specific-directory`,  `cd C:\Users\specific-directory` takes you to a **specific directory**

   * ❗ `git init` - initialization new Git repository in your project directory (create new system folder .git).

   _After you have finished working on project files:_

   * `git status` - show what files were changed and are not tracked by Git.

   * ❗✨ `git add . ` - add all files to Git. 

     (`git rm --cached <file>`- unstage and remove paths)

   * ❗✨ `git commit -m 'commit message'` - save the changes to the project history.

   * `git branch -M main` rename branch "master" to "main"

   * ❗ `git remote add origin https://github.com/user/repo.git` - set a new remote

   * ❗✨ `git push -u origin master` or `git push -u origin main` - push your local changes to your remote repository (master or main branch)




***

[▲ Page Up](#git--github)

## CONFIGURE TOOLING
### Configure user information (GitHub credentials) for all local repositories:
Name and email will be attached to your commit transactions
```
$ git config --global user.name "name" 
$ git config --global user.email "email address" 
```
`$ git config --list` check your settings  

Shows the URLs of remotes you connected:
```
$ git remote -v
origin	https://github.com/name/repo(fetch)
origin	https://github.com/name/repo(push)
```

***

### Line ending conversion:<br>
*Git configuration options, helping avoid cross-platform collaborations issues:*

<table>
<tr><td> Linux, macOS ... </td><td> LF (line feed) </td></tr>
<tr></tr>
<tr><td> Microsoft Windows, DOS ... </td><td> CR (carriage return) + <br> LF (line feed) or <br> CRLF </td></tr>
</table>

<u>**Windows:**</u>  convert `LF` into `CRLF` by setting `core.autocrlf` `true` when you check out code:
```
$ git config --global core.autocrlf true
```
<u>**Linux** or **macOS:**</u> convert `CRLF` to `LF` by setting `core.autocrlf` to `input`:
```
$ git config --global core.autocrlf input
```
http://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration#_formatting_and_whitespace
***

[▲ Page Up](#git--github)


## Set a new remote:

```
git remote add origin https://github.com/user/repo.git
```

***

## Create new local repositories:

```
$ git init [project-name] (Creates a new local repository with the specified name)
```
```
$ git clone [url] (Downloads a project and its entire version history)
```

***

[▲ Page Up](#git--github)


## Update the local repository from remote:

🚀  
```
git pull [remote repository] [branch]
```

***

## Undo git pull

```
git reflog

aa2fefa HEAD@{0}: commit: your commit message 3
bb5e5aa HEAD@{1}: commit: your commit message 2
89a81b0 HEAD@{2}: commit (initial): your commit message 1 

git reset --hard aa2fefa (where aa2fefa is your last commit id)
```

## Branching a repository:

🚀  
```
git branch [name of a new branch] 
or
git checkout -b [name of a new branch]
or 
git checkout [master or another branch]
```


`git merge [branch]` combines the specified branch’s history into the current branch

`$ git branch -d [branch-name]` deletes the specified branch

`git branch` shows all local branches of your repo. Your current branch will be starred

`git branch --show-current` shows your current branch

***

## Commit and push:

🚀 
``` 
git add .
or
git add [filename]
```
🚀 

```
git commit -m "message"
```

🚀 
```
git push --all origin
or
git push -u origin
``` 

***

[▲ Page Up](#git--github)


## Refactor file names:

```
git rm [file] (delete the file from the working directory and stages the deletion)
```
```
git mv [file-original] [file-renamed] (changes the file name and prepares it for commit)
```

***

## Remove folder from GitHub

**via GitHub interface**

> Delete all files inside the folder and GitHub deletes the folder automatically. *You cannot remove the whole folder directly via GitHub interface


**via local repository**

> `git rm -r folder-name` 

> `git commit -m "your commit"`

> `git push origin master`

*delete files `rm` , directories `rm -r`

***

[▲ Page Up](#git--github)


## Solving errors:


❓ **_Permission denied_** during upload repo,

<ins>_example_</ins>

```
$ git push --all origin
remote: Permission to Username/repo.git denied to anotherUsername.
fatal: unable to access 'https://github.com/currentUsername/repo.git/': The requested URL returned error: 403
```
❕ <ins>_solution_</ins>

- Change  GitHub credentials (account and password)

  Windows:

  - go to Credential Manager (_Control Panel\All Control Panel Items\Credential Manager -> Windows credentials -> Generic credentials_)

  - find _git:https//github.com_ and remove the Github keys

- also check your settings  `$ git config --list`, set new if needed
```
$ git config --global user.name "[name]" 
$ git config --global user.email "[email address]"
```

<table>
<tr>
<td>

❓ **_refusing to merge unrelated histories_**

<ins>_example_</ins>

```fatal: refusing to merge unrelated histories```

❕  <ins>_solution_</ins>

```git pull origin master --allow-unrelated-histories```

the command is used to merge two histories of project, that started their life independently

</td>
</tr>
</table>

[▲ Page Up](#git--github)

---

### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---