Below is a large list of some useful commands for Git Version Control. You may not use them all in the same day, but you will most likely use them at least once and very often more than that.

Git commands
============

---

## Setup

<code>git clone url</code>

> Clone a repository specified by url. This is similar to “checkout” in some other version control systems such as Subversion and CVS.

<code>git init</code>

> Create an new git repository in the current directory or reinitialize an existing one. 

<code>git init --bare</code>

> Create an new git repository in the current directory without an associated working tree. This is useful for repositories that serve as mirrors. 

<code>git update-server-info</code>

> Allow a git repository to act as a dumb server (for remote access). 

## Adding/Deleting

<code>git add file1 file2 ...</code>

> Add file1, file2, etc. to the project.

<code>git add dir</code>

> Add all files under directory dir to the project, including subdirectories. 

<code>git add .</code>

> Add all files under the current directory to the project, including subdirectories. 

<code>git rm file1 file2 ...</code>

> Remove file1, file2, etc. from the project (and the filesystem). 

## Commiting

<code>git commit file1 file2 ... [-m msg]</code>

> Commit changes in file1, file2, etc., optionally using commit message msg or otherwise opening editor for commit message entry. 

<code>git commit -a [-m msg]</code>

> Commit changes made to all tracked files since the last commit, optionally using commit message msg or otherwise opening editor for commit message entry. 

<code>git commit --amend file1 file2 ... [-m msg]</code>

> Re-commit previous commit, including file1, file2, etc., using previous commit message or, optionally, a new one given by msg. 

## Sharing

<code>git push [remote]</code>

> Update the remote repository named remote with commits across all branches that are common between your local repository and remote. If remote is not specified, but a remote named “origin” is defined, then remote defaults to “origin”. Local branches that were never pushed to the server in the first place are not shared. 

<code>git push remote branch</code>

> Update the remote repository named remote (e.g. “origin”) with commits made to branch since the last push. This is always required for new local branches (including “master” in a new repository). After the first explicit push, “git push” by itself is sufficient. 

<code>git pull remote</code>

> Update the current branch with changes from the remote named remote (defaults to “origin” if not given). Note that for this to work, “.git/config” must define merge configuration variables for the current branch.

## Information

### Changes and Differences

<code>git status</code>

> Show files added to the index, files with changes, and untracked files. 

<code>git diff</code>

> Show unstaged changes made since your last commit. 

<code>git diff --cached</code>

> Show changes staged for commit (i.e., difference between index and last commit). 

<code>git diff HEAD</code>

> Show changes (staged and unstaged) in working directory since last commit. 

<code>git diff rev [path(s)]</code>

> Show differences between working directory and revision rev, optionally limiting comparison to files found in one or more space-separated file paths or subdirectories given by path(s). 

<code>git diff rev1..rev2 [path(s)]</code>

> Show differences between two revisions, rev1 and rev2, optionally limiting comparison to files found in one or more space-separated file paths or subdirectories given by path(s). 

<code>git diff rev1...rev2 [path(s)]</code>

> Show differences between the last common ancestor of two revisions, rev1 and rev2, optionally limiting comparison to files found in one or more space-separated file paths or subdirectories given by path(s). 

### File and Directory Contents

<code>git show rev:file</code>

> Show contents of file (specified relative to the project root) from revision rev. 

<code>git ls-files [-t]</code>

> Show all tracked files (“-t” shows file status). 

<code>git ls-files --others</code>

> Show all untracked files. 

### Commit History

<code>git log</code>

> Show recent commits, most recent on top. 

<code>git log [path(s)]</code>

> Show recent commits, most recent on top, limited to the file or files found on path(s) if given. 

<code>git log -p</code>

> Show recent commits, most recent on top, with full diffs. 

<code>git log -p [path(s)]</code>

> Show recent commits, most recent on top, with full diffs, limited to files found in one or more space-separated file paths or subdirectories given by path(s). 

<code>git log -g</code>

> Show recent commits, most recent on top, walking the full reflog entries instead of the commit ancestry chain up to the current HEAD. By default, “git log” reports all commits only up to the current HEAD, even if HEAD has descendents on the current branch (as, for example, might happen if you ran “git reset rev” to move HEAD to a previous point in history). The “-g” option will report the full history. 

<code>git log --stat [path(s)]</code>

> Show recent commits, with stats (files changed, insertions, and deletions), optionally limited to files found in one or more space-separated file paths or subdirectories given by path(s). 

<code>git log --author=author</code>

> Show recent commits, only by author.

<code>git log --after="MMM DD YYYY"</code>

> Show commits that occur after a certain date, e.g. “Jun 20 2008″. 

<code>git log --before="MMM DD YYYY"</code>

> Show commits that occur before a certain date. 

<code>git whatchanged file</code>

> Show only the commits which affected file listing the most recent first. 

<code>git blame file</code>

> Show who authored each line in file. 

<code>git blame file rev</code>

> Show who authored each line in file as of rev (allows blame to go back in time). 

<code>git rev-list --all</code>

> List all commits. 

<code>git rev-list rev1..rev2</code>

> List all commits between rev1 and rev2. 

<code>git show rev</code>

> Show the changeset (diff) of a commit specified by rev. 

<code>git show rev -- path(s)</code>

> Show the changeset (diff) of a commit rev , optionally limited to files found in one or more space-separated file paths or subdirectories given by path(s). 

## Searching

### Searching for Content

<code>git grep regexp</code>

> Search working tree for text matching regular expression regexp. 

<code>git grep -e regexp1 [--or] -e regexp2</code>

> Search working tree for lines of text matching regular expression regexp1 or regexp2. 

<code>git grep -e regexp1 --and -e regexp2</code>

> Search working tree for lines of text matching regular expression regexp1 and regexp2, reporting file paths only. 

<code>git grep -l --all-match -e regexp1 -e regexp2</code>

> Search working tree for files that have lines of text matching regular expression regexp1 and lines of text matching regular expression regexp2. 

<code>git grep regexp $(git rev-list --all)</code>

> Search all revisions for text matching regular expression regexp. 

<code>git grep regexp $(git rev-list rev1..rev2)</code>

> Search all revisions between rev1 and rev2 for text matching regular expression regexp. 

### Searching Logs and Commit History

<code>git log --grep regexp</code>

> Search commit logs for lines of text matching regular expression regexp. 

<code>git log --grep regexp1 --grep regexp2</code>

> Search commit logs for lines of text matching regular expression regexp1 or regexp2. 

<code>git log --grep regexp1 --and --grep regexp2</code>

> Search commit logs for lines of text matching regular expression regexp1 and regexp2. 

## Branching

### Listing Branches

<code>git branch</code>

> List all local branches. 

<code>git branch -r</code>

> List all local and remote branches. 

### Creating Branches

<code>git branch new-branch</code>

> Create a new branch named new-branch, based on current branch. 

<code>git branch new-branch rev</code>

> Create a new branch named new-branch, based on revision specified by tree-ish rev. 

<code>git branch --track new-branch remote/remote-branch</code>

> Create a new tracking branch named new-branch, referencing, and pushing/pulling from, the branch named remote-branch on remote repository named remote. 

### Checking Out Branches/Revisions

<code>git checkout branch</code>

> Switch to branch named branch. This updates the working tree to reflect the state of the branch named branch, and sets HEAD to “.git/refs/heads/branch”. 

<code>git checkout rev</code>

> Switch to revision specified by tree-ish rev, without explicitly branching. Running “git checkout -b new-branch” will create a branch from the checked out version. 

### Simultaneous Creating and Switching Branches

<code>git checkout -b new-branch</code>

> Create a new branch named new-branch, referencing the current branch, and check it out. 

<code>git checkout -b new-branch rev</code>

> Create a new branch named new-branch based on the tree-ish rev, update the working tree to reflect its state, and check it out (switch to it). 

### Deleting Branches

<code>git branch -d branch</code>

> Delete the local branch named branch (fails if branch is not reachable from the current branch). 

<code>git branch -D branch</code>

> Force delete of the local branch named branch (works even if branch is not reachable from the current branch). 

<code>git branch -d -r remote/branch</code>

> Delete a “local remote” branch, i.e. a local tracking branch. 

<code>git push remote :heads/branch</code>

> Delete a branch named branch from a remote repository. 

## Merging

In all of the following, a merge strategy can be specified by the “-s strategy” argument, which can be one of: “resolve”, “recursive”, “octopus”, “ours”, or “subtree”. If you tried a merge which resulted in a complex conflicts and would want to start over, you can recover with “git reset –hard”. If you accidently merged and want to unmerge, you can “git reset –hard ORIG_HEAD”. 

<code>git merge branch</code>

> Merge branch branch into the current branch and commit the result. This command is idempotent and can be run as many times as needed to keep the current branch up-to-date with changes in branch. 

<code>git merge branch --no-commit</code>

> Merge branch branch into the current branch, but do not autocommit the result. Allows for inspection or tweaking of the merge result before committing. 

<code>git merge branch --squash --commit</code>

> Merge branch branch into the current branch as a single commit. 

## Undoing

Reverting is different from resetting in that reverts usually create new history while resets usually remove existing history. The changes of a revert are applied to the current state of the repository, and, if committed, results in a new repository state descending from the current one. Reverts are safe to publish even if they revert a previously published commit, and, in fact, are the correct way of dealing with the undoing of published commits. Resetting, on the other hand, represents (a possibly selective) “rewind” to a previous state in the history “starting again” from there. Resets should never be committed if they undo commits that have been published or pushed to remote repositories, as this would result in invalid object histories and commit ID’s in the remote repositories. 

### Reverting

<code>git revert rev</code>

> Revert the changes introduced by rev, and record a new commit that records it. This does not do the same thing as similarly named commands in other VCS’s such as “svn revert” or “bzr revert”. 

<code>git checkout path(s)</code>

> Re-checkout file or files specified by path(s), overwriting any local changes. This is most similar to “svn revert”.

<codegit checkout -- path(s)</code>

> As above, but use this syntax if you have a branch or tag with the same name as a path given in path(s). 

<code>git checkout rev path(s)</code>

> Re-checkout file or files specified by path(s) to version specified by rev (which may be specified using a SHA1 commit ID, branch name, or tag), overwriting any local changes. 

<code>git checkout -f</code>

> Throw away all local changes since last commit, restoring working tree to last committed state (plus untracked files) and clearing index. Unlike “git reset –hard”, does not move HEAD, and so will not, for example, cleanly forget about a failed merged: use “git reset –hard” for this. 

### Resetting

<code>git reset</code>

> Resets the index (i.e., removes all changes staged for commit) but does not modify the working tree (i.e., the changes in the files are preserved), and does not change HEAD.

<code>git reset rev -- path(s)</code>

> Restores file or files specified by path(s) to revision specified by rev, without changing HEAD. 

<code>git reset rev</code>

> Sets the current HEAD to the commit specified by rev (which may be specified using a SHA1 commit ID, branch name, or tag), and resets the index but not the working tree (i.e current changes in the working tree are preserved). 

<code>git reset --soft rev</code>

> Sets the current HEAD to the commit specified by rev, and does not modify the working tree, but keeps changes in the index for editing. For example, if something was forgotten or omitted in the previous commit, “git reset –soft HEAD^” will undo the last commit, and keep all changes in the index for editing and the next commit. 

<code>git reset --hard</code>

> Throw away all local changes since last commit, restoring working tree to last committed state (plus untracked files) and resetting both index and HEAD. 

<code>git reset --hard rev</code>

> Sets the current HEAD to the commit specified by rev, and changes the working tree to mirror the new HEAD (plus untracked files). For example, “git reset –hard ORIG_HEAD” will undo the most recent successful merge and any changes that occurred after. Useful for forgetting about the merge just done. If there are conflicts (the merge was not successful), use “git reset –hard” instead. 

## Stashing

Use “<code>git stash</code>” when you want to record the current state of the working directory and the index, but want to go back to a clean working directory. The command saves your local modifications away and reverts the working directory to match the HEAD commit. 

<code>git stash save [msg]</code>

> Save your local modifications to a new stash, and run “git reset –hard” to revert them. This is the default action when no subcommand is given. If msg is not explicitly given, then it defaults to “WIP on branch” where “branch” is the current branch name. 

<code>git stash list</code>

> List all current stashes. 

<code>git stash apply [stash]</code>

> Restore the changes recorded in the stash on top of the current working tree state. When no stash is given, applies the latest one (stash@{0}). The working directory must match the index. 

<code>git stash pop [stash]</code>

> Remove a single stashed state from the stash list and apply on top of the current working tree state. When no stash is given, the latest one (stash@{0}) is assumed.

<code>git stash clear</code>

> Remove all the stashed states. 

<code>git stash drop [stash]</code>

> Remove a single stashed state from the stash list. When no stash is given, it removes the latest one. i.e. stash@{0}. 

<code>git stash branch new-branch [stash]</code>

> Creates and checks out a new branch named new-branch starting from the commit at which the stash was originally created, applies the changes recorded in stash to the new working tree and index, then drops the stash if that completes successfully. When no stash is given, applies the latest one.

## Cleaning

<code>git clean -f</code>

> Remove all untracked files from working copy. 

<code>git clean -fd</code>

> Remove all untracked files and directories from working copy. 

<code>git clean -fX</code>

> Remove all ignored files from working copy. 

<code>git clean -fXd</code>

> Remove all ignored files and directories from working copy. 

<code>git clean -fx</code>

> Remove all untracked and ignored files from working copy. 

<code>git clean -fxd</code>

> Remove all untracked and ignored files and directories from working copy. 

## Remotes

<code>git remote add remote url</code>

> Adds a remote named remote for the repository at url. 

<code>git rm remote url</code>

> Remove reference to remote repository named remote: all tracking branches and configuration settings for remote are removed. 

<code>git push remote :heads/branch</code>

> Delete the branch branch from the remote repository named remote. 

<code>git remote prune remote</code>

> Prune deleted remote branches from git branch listing. These branches have already been removed from the remote repository named remote, but are still locally available in “remotes/remote”. 

## Plumbing

<code>test sha1-A = $(git merge-base sha1-B)</code>

> Determine if merging sha1-B into sha1-A is achievable as a fast forward; non-zero exit status is false.

## Configuration

You can add “<code>--global</code>” after “<code>git config</code>” to any of these commands to make it apply to all git repositories (writes to ~/.gitconfig). 

<code>git config user.email author@email.com</code>

> Set email for commit messages.

<code>git config user.name 'author name'</code>

> Set name for commit messages. 

<code>git config branch.autosetupmerge true</code>

> Tells git-branch and git-checkout to setup new branches so that <code>git-pull(1)</code> will appropriately merge from that remote branch. Recommended. Without this, you will have to add “<code>--track</code>” to your branch command or manually merge remote tracking branches with “<code>fetch</code>” and then “<code>merge</code>”. 

## Environment Variables

<code>GIT_AUTHOR_NAME, GIT_COMMITTER_NAME</code>

> Full name to be recorded in any newly created commits. Overrides user.name in .git/config. 

<code>GIT_AUTHOR_EMAIL, GIT_COMMITTER_EMAIL</code>

> Email address to be recorded in any newly created commits. Overrides user.email in .git/config.