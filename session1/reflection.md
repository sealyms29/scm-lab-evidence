# Session 1 Reflection

Name: Mishell
Student ID: 97519
Method: All local work in this session was done using the Git command line in Windows PowerShell.

## Q1. Why is a commit history useful when maintaining software?

A commit history records what changed, who changed it, when, and why, so a maintainer does not have to guess how the code reached its current state. For example, if the project suddenly started tracking files that should be ignored, I could run `git log --oneline` and see that `.gitignore` was only added in commit `c0d1888`, so anything committed before that point may need checking. In the same way, if a bug appears in a real system, the history lets the team go back commit by commit to find the exact change that introduced it, instead of reading the whole codebase. Because each of my commits did one small thing with a clear message, such as "Add student name to README", each step is easy to understand and easy to undo if needed. Without this history, every fix would depend on someone's memory.

## Q2. What is the difference between Git and GitHub?

Git is the version control program installed on my own computer, while GitHub is an online service that stores Git repositories and adds collaboration features on top. My `scm-lab-evidence` repository shows this clearly: I created it with `git init` and made several commits and a branch merge entirely offline, and GitHub knew nothing about it until I ran `git push`. My GitHub Skills repository, `skills-introduction-to-github`, was the opposite case, because I did everything in the browser and never used Git on my laptop for it. Features such as pull requests and the Actions bot that checked my progress exist only on GitHub, not in Git itself. In short, Git does the version control, and GitHub is the place where repositories are shared and reviewed.

## Q3. What risk does working on a branch with a pull request reduce?

Working on a branch keeps unfinished or wrong changes away from `main`, which is the version everyone else depends on. In the GitHub Skills exercise, my change was made on the branch `my-first-branch` and only reached `main` after I opened pull request #2 ("Add my first file") and merged it. This reduces the risk of breaking the main code with a careless edit, because the change can be checked before it is merged. In a team, the pull request also gives other members a chance to review the work and the automated checks a chance to run. If the change turns out to be bad, the branch can simply be dropped without affecting `main`.

## Q4. Which commands changed only my computer, and which changed GitHub?

Most of the commands in this session changed only my computer: `git init`, `git add`, `git commit`, `git diff`, `git status`, `git log`, `git switch`, `git merge`, `git branch -d` and `git restore` all work on the local repository. `git remote add origin` also stayed local, because it only saved the GitHub address in my repository settings. `git clone` and `git pull` read from GitHub but only changed my computer, by creating the teammate folder and by bringing the teammate commit into my original folder. The only command that changed GitHub was `git push`, which I used for the first upload, for the teammate commit, and for this reflection. Creating the empty repository and completing the GitHub Skills steps also changed GitHub, but I did those in the browser, not with Git commands.

## Concept table (corrected after comparing with Appendix A)

| Term | My definition |
|---|---|
| Repository | A project folder together with the full history of every change that was committed to it. |
| Working tree (working directory) | The actual files I can see and edit on my computer at the moment. |
| Staging area (index) | A holding area for the changes I have chosen with `git add` to go into the next commit. |
| Commit | A saved snapshot of the staged changes, with a message, author name and date. |
| Branch | A movable pointer to a line of commits, so that work can be done in parallel without touching `main`. |
| Merge | Combining the commits from one branch into another branch. |
| Remote | A copy of the repository kept on another server, such as `origin` on GitHub. |
| Push / Pull / Clone | Push uploads my local commits to the remote; pull downloads new commits from the remote and merges them into my branch; clone copies a remote repository to my computer for the first time. |
