# TODO #

  * http://help.github.com/git-cheat-sheets/
  * http://think-like-a-git.net/epic.html
  * http://www.vogella.de/articles/Git/article.html
  * http://www.arthurkoziel.com/2008/05/02/git-configuration/

```
ssh -v git@github.com

# Initialize GIT repository and create initial commit
$ git init
$ git add -A; git commit -am "Awesome Module, day one"

//---
git add .
git status // to see what changes are going to be commited
git commit -m 'Some descriptive commit message'
git push origin master
Now, when I use gh-pages, there are only a few more commands that I have to use after the above:

git checkout gh-pages // go to the gh-pages branch
git rebase master // bring gh-pages up to date with master
git push origin gh-pages // commit the changes
git checkout master // return to the master branch

git push --force origin master // The evil ^^

//---

git status
git fetch origin
git pull origin master


Commentaire ?

esc + :wq + enter

//---

mkdir FastWebStart
cd FastWebStart
git init
touch README
git add README
git commit -m 'first commit'
git remote add origin git@github.com:molokoloco/FastWebStart.git
git push origin master

//---

git commit 'DOM of sprites elements are now re-used + added options presets too ;)'

declare -x GIT_SSH="C:\Program Files\Git\bin\ssh.exe"
http://help.github.com/troubleshooting-ssh/

git log --pretty=oneline

git config --global user.name "Your Name"
git config --global user.email "your_email@whatever.com"

//---

 http://doc.fedora-fr.org/wiki/Gestion_et_contr%C3%B4le_de_versions_avec_Git

to create a branch (by typing git branch foo)

git@github.com:molokoloco/branding.git

$ git clone git@github.com:dash30/thinktank.git 
$ git remote add upstream git://github.com/ginatrapani/thinktank.git

//---

$ git fetch upstream 
$ git checkout 100-retweet-bugfix
$ git rebase upstream

//---

git add .
git commit -m 'Fixing some code...'
git push ssh://git@github.com/molokoloco/jQuery.boxFx.git master:master

// Committing all changes in a repository

git commit -a -m 'Fixing some code...'

//---
// Undo a commit and redo

// If it's a private branch you can amend the commit:
git commit --amend

// If it's a shared branch you'll have to make a new commit:
git commit -m 'Remove accidental .class files.'
git push

```

  * http://gitref.org/branching/#tag

```
$ git tag -a v0.9 558151a
$ git log --oneline --decorate --graph

$ git checkout develop
$ git push --tags

$ git tag -a v0.94 -m 'Version 0.94'
$ ./git tag -l v1.4.2.*
// v1.4.2.1 v1.4.2.2 ...


```

FROM : https://medium.com/@thomas_blaymire/git-commands-for-web-developers-6868a34df739#.luzcj9tr6

```
Basics
1. How to start a git repo? = git init 
2. How to remove a git repo? = rm -rf .git
3. How to add a file to the repo? = git add 
4. How to commit a change? = git commit -m “message”
5. How to edit a commit message? = git commit -amend -m 
6. How to change user config? = git config global edit add dashes 
7. How to commit all changes same line? = git commit -a -m “”
8. How to view the status of a project? = git status
9. What is the staging area? = after git add this is staging location
10. How to log all git commit history? = git log
11. How to log all git commit on one line? = git log — oneline
12. How to display a fancy graphical view of commits? = git log — graph — decorate — pretty=oneline — abbrev-commit
13. How to see the code from a commit? = git checkout 7cb4e 
14. How to see the changes to a specific file? = git cat filename 
15. How to go back to branch master (latest)? = checkout master
16. How to see the difference between versions? = git diff 7cb4e 98541
17. How to undo when a file is wrong (staged)? = git reset HEAD css/custom.css
18. How to undo when a file is wrong (committed)? = git checkout HEAD^ css/custom.css
19. How to show what has changed from last time? = git diff
“Commit often and use relevant short commit messages to what you have changed”
Git Branching
A branch in Git is simply a lightweight movable pointer to an individual commit.
1. How to create a branch? = git branch foo_feature 
2. How to switch to the new branch? = git checkout foo_feature 
3. How to see the commit log of new branch? = git log 
4. How to create a branch and switch to? = git checkout -b bar_feature 
5. How to list all branches? = git branch 
6. How to delete a branch? (must switch branch) = git branch -D bar_feature
Git Merging
“Like the opposite of branching, it will bring all changes and commits into one timeline”
1. How to merge a branch? = git merge foo_feature 
2. How to edit conflicted file? = nano file 1 (will show both changes) remove conflict markers (keep both changes)
3. How to combine conflicted files? = nano file 1 (simply add a comma between changes)
4. After conflict changed? = git add file1 then git commit
Remote Repositories
This is where you can essentially clone a centralised repo then you can work on a specific task within that project the same time as someone thousands of miles away who is working remotely.
How to clone a repo to your local machine? = git clone http:// my_project or local folder 
2. Show all remotes available? = git remote (origin the original copy)
3. How to manually add a remote repo? = git remote add /path 
4. How to push a commit to the remote repo? = git push (remote needs to know name branch) 
5. How to push a commit with a branch? = git push origin new_feature (branch name)
These are just a few of my most used however if you want to learn more useful commands view the official git documentation.
```
