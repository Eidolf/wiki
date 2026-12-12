---
title: Github
description: Git commands for managing GitHub
published: true
date: 2026-04-17T12:51:10.238Z
tags: git, development
editor: markdown
dateCreated: 2026-04-15T00:57:18.294Z
---

# Configuration
## Reading
`git config --global user.name` | Read username
`git config --global user.email` | Read user email
## Setting
### User Data
To create commits with the right person, you should adjust the global configuration.
`git config --global user.name "Your Name"` | Set the GitHub username
`git config --global user.email "your_email@example.com"` | Set the GitHub user email address

# Standard Tasks
## Pull (Pull data from GitHub)
`git pull`

### Rebase
If the local state has not yet been updated with newer data on GitHub, yet you have still made local changes, you cannot perform a normal pull or sync.
Here the cloud data must be re-applied in order, which is done with **--rebase**
`git pull --rebase`

## Push (Push data to GitHub)
`git push`

# Advanced Tasks
## Change Author of the Last Commit
When committing, it can happen that the wrong name is accidentally stored in the settings and you want to change this wrong author back, because otherwise the commit history looks messy.
`git commit --amend --reset-author`
After this command, a forced push must be performed
`git push -f`

## Clean Up Git History

1. Checkout/create an orphan branch (this branch does not appear in the git branch command):
`git checkout --orphan latest_branch`

2. Add all files to the newly created branch:
`git add -A`

3. Commit the changes:
`git commit -am "commit message"`

4. Delete the main branch (default branch) (this step is permanent):
`git branch -D main`

5. Rename the current branch to main:
`git branch -m main`

6. Finally: all changes are complete locally; now force-update the remote repository:
`git push -f origin main`
### Source
https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github