## Git & GitHub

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
## CONFIGURE TOOLING
### Configure user information for all local repositories:
```
$ git config --global user.name "[name]" 
(Sets the name you want to be attached to your commit transactions)
```
```
$ git config --global user.email "[email address]" 
(Sets the email you want to be attached to your commit transactions)
```

Shows the URLs of remotes you connected:
```
$ git remote -v
origin	https://github.com/name/repo(fetch)
origin	https://github.com/name/repo(push)
```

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

## Branching a repository:

🚀  
```
git branch [name of a new branch] 
or
git checkout -b [name of a new branch]
or 
git checkout [master or another branch]
```

```
git merge [branch] (combines the specified branch’s history into the current branch)
```

```
$ git branch -d [branch-name] (deletes the specified branch)
```

***

## Commit and push:

🚀 
```
git add -A
or 
git add --all 
or 
git add .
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

<table>
<tr>
<td>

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

</td>
</tr>
</table>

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