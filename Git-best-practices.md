### **Index**
* [Useful Git Commands](git-best-practices#useful-git-commands)
* [Branches and Tags](git-best-practices#branches-and-tags)
  * [What a Branch is](git-best-practices#-what-a-branch-is)
  * [What a tag is](git-best-practices#-what-a-tag-is)
  * [Tags vs. branches](git-best-practices#-tags-vs-branches)
* [Commit early and often](git-best-practices#commit-early-and-often)
* [Don't panic](git-best-practices#dont-panic)
* [Backups](git-best-practices#backups)
* [Published history](git-best-practices#published-history)
* [Workflows](git-best-practices#workflows)
  * [Distributed workflows](git-best-practices#distributed-workflows)
  * [Release tagging](git-best-practices#release-tagging)
  * [Security model](git-best-practices#security-model)

---

Best Practices vary from environment to environment, and there is no One True Answer, but still, this should help guide you on how to use git in general.

Useful Git Commands
-------------------
A page full of useful git commands to go over (or even to refresh your memory) is found [here](useful-git-commands).

Branches and Tags
-----------------
## &nbsp;&nbsp;&nbsp;&nbsp; What a Branch is

* __branches__ are symbolic names for line of development. New commits are created on top of branch. The branch pointer naturally advances, pointing to newer and newer commits.

More about what a branch is can be found [here](https://git-scm.com/book/en/v1/Git-Branching-What-a-Branch-Is).

### &nbsp;&nbsp; master branch

The __master__ branch is the main branch of the project (where all the latest ___stable___ code should be committed to and where all branches should merge to when stable).

A project is not necessarily deployed from the master branch; it is best to create a snapshot of the project (tag, see below) and deploy it from there.

## &nbsp;&nbsp;&nbsp;&nbsp; What a tag is

* __tags__ are symbolic names for a given revision. They always point to the same object (usually: to the same revision); they do not change.

More about what a branch is can be found [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging).

## &nbsp;&nbsp;&nbsp;&nbsp; Tags vs. branches

A tag represents a version of a particular branch at a moment in time. A branch represents a separate thread of development that may run concurrently with other development efforts on the same code base. Changes to a branch may eventually be merged back into another branch to unify them.

Usually you'll tag a particular version so that you can recreate it, e.g., this is the version we shipped to XYZ Corp. A branch is more of a strategy to provide on-going updates on a particular version of the code while continuing to do development on it. You'll make a branch of the delivered version, continue development on the main line, but make bug fixes to the branch that represents the delivered version. Eventually, you'll merge these bug fixes back into the main line. Often you'll use both branching and tagging together. You'll have various tags that may apply both to the main line and its branches marking particular versions (those delivered to customers, for instance) along each branch that you may want to recreate -- for delivery, bug diagnosis, etc.

Commit early and often
----------------------
Git only takes full responsibility for your data when you commit. If you fail to commit and then do something poorly thought out, you can run into trouble. Additionally, having periodic checkpoints means that you can understand how you broke something.

Don't panic
-----------
As long as you have committed your work (or in many cases even added it with <code>git add</code>) your work will not be lost for at least two weeks unless you really work at it (run commands that manually purge it).

See [on undoing, fixing, or removing commits in git](sausage-making) if you want to fix a particular problematic commit or commits, as opposed to attempting to locate lost data.

When attempting to find your lost commits, first make sure you will not lose any current work. You should commit or stash your current work before performing any recovery efforts that might destroy your current work and perhaps take backups of it (see [[Ngplt:git:Best_practices#Backup | Backups]] below). After finding the commits you can reset, rebase, cherry-pick, merge, or otherwise do what is necessary to get the commit history and work tree you desire.

There are three places where "lost" changes can be hiding. They might be in the reflog (<code>git log -g</code>), they might be in lost&found (<code>git fsck --unreachable</code>), or they might have been stashed (<code>git stash list</code>).

* reflog

> The reflog is where you should look first and by default. It shows you each commit that modified the git repository. You can use it to find the commit name (SHA-1) of the state of the repository before (and after) you typed that command. While you are free to go through the reflog manually (git log -g) or searching it (git log -Sfoo -g), you can also visualize the repository using the following command (Look for dots without children and without green labels)

> <code>gitk --all --date-order $(git log -g --pretty=%H)</code>

* Lost and found

>Commits or other git data that are no longer reachable through any reference name (branch, tag, etc) are called "dangling" and may be  found using fsck. There are legitimate reasons why objects may be dangling through standard actions and normally over 99% of them are  entirely uninteresting for this reason.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Dangling Commit

> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; These are the most likely candidates for finding lost data. A dangling commit is a commit no longer reachable by any branch or tag. This can happen due to resets and rebases and are normal. <code>git show SHA-1</code> will let you inspect them.
 
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The following command helps you visualize these dangling commits. Look for dots without children and without green labels.
> 
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <code>gitk --all --date-order $(git fsck | grep "dangling commit" | awk '{print $3;}')</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Dangling Blob

> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  A dangling blob is a file that was not attached to a commit. This is often caused by git adds that were superceded before commit or merge conflicts. Inspect these files with

> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <code>git show SHA-1</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Dangling Tree

> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A dangling tree is a directory tree of files that was not attached to a commit. These are rarely interesting, and often caused by merge conflicts. Inspect these files with <code>git ls-tree -r SHA-1</code>

* Stashes

> Finally, you may have stashed the data instead of committing it and then forgotten about it. You can use the git stash list command or inspect them visually using:

> <code>gitk --all --date-order $(git stash list | awk -F: '{print $1};')</code>:

* Misplaced

> Another option is that your commit is not lost. Perhaps the commit was just made on a different branch from what you remember. Using <code>git log -Sfoo --all</code> and <code>gitk --all --date-order</code> to try and hunt for your commits on known branches.

* Look elsewhere

> Finally, you should check your backups, testing copies, ask the other people who have a copy of the repo, and look in other repos.

Backups
-------
As best practice, it is always recommended to take backups. However, you already may have a highly redundant distributed ad-hoc backup system in place! This is because essentially every clone is a backup. In many cases, you may want to use a clone for git experiments to perfect your method before trying it for real (this is most useful for git filter-branch and similar commands where your goal is to permanently destroy history without recourse—if you mess it up you may not have recourse). Still, probably you need a more formal system as well.

Traditional backups are still appropriate, and clones do not save git configurations, the working directory and index, non-standard refs, or dangling objects anyway. A normal tarball, cp, rsync, zip, rar or similar backup copy will be a perfectly fine backup. As long as the underlying filesystem doesn't reorder git I/O dramatically and there is not a long time delay between the scanning of the directory and the retrieval of the files, the resulting copy of .git should be consistent under almost all circumstances including if taken while git operations are in progress, though see also [discussions about custom backup techniques to ensure git consistency](http://thread.gmane.org/gmane.comp.version-control.git/168699). Of course, if you have a backup from in the middle of a git operation, you might need to do some recovery. The data should all be present though. When performing git experiments involving items other than normally reachable commits, a copy instead of a clone may be more appropriate.

However, if you want a "pure git" solution that clones everything in a directory of repos, something like this may be what you need:
<pre>cd /src/backupgit
ls -F . | grep / > /tmp/.gitmissing1
ssh -n git.example.com ls -F /src/git/. | grep / > /tmp/.gitmissing2
diff /tmp/.gitmissing1 /tmp/.gitmissing2 | egrep '^>' |
  while read x f; do
    git clone --bare --mirror ssh://git.example.com/src/git/$$f $$f
  done
rm -f /tmp/.gitmissing1 /tmp/.gitmissing2
for f in */.; do (cd $$f; echo $$f; git fetch); done</pre>

Published history
-----------------

Once you git push (or in theory someone pulls from your repo) your changes to the authoritative upstream repository or otherwise make the commits or tags publicly visible, you should ideally consider those commits are there forever. If you later find out that you messed up, make new commits that fix the problems (possibly by revert, possibly by patching, etc).

Git allows you to rewrite public history, however, it is problematic for everyone and thus it is just not best practice to do so.

But on occasion, if well manage, there are times when changing published history is perhaps a normal course of business. You can plan for particular branches (integration branches especially) or (better) special alternate repositories to be continually rewritten as a matter of course. You see this in git.git with the "pu" branch, for example. Obviously this process must be well controlled and ideally done by one of the most experienced and well trusted engineers (because auditing merges (and worse, non-merge commits) you have essentially seen before is extremely tedious, boring, and error prone and you have lost the protection of git's cryptographic history validation).

Workflows
---------

One cannot specify a workflow as the best practice for using git since it depends heavily on the size and type of project and the skill of users, developers, and release engineers; however both reflexive avoidance of branches due to other SCM systems and reflexive overuse of branches (since branches are actually easy with git) is most likely ignorance. Pick the style that best suits your project and don't worry about user's tactical uses of private branches.

Branch workflows

Answering the following questions helps you choose a branch workflow:

* Where do important phases of development occur?
* How can you identify (and backport) groups of related change?
* Do you have work which often needs to be updated in multiple distinct long-lived branches?
* What happens when emergency patches are required?
* What should a branch for a particular purpose (including user-tactical) be named?
* What is the lifecycle of a branch?

See the following references for more information on branch workflows.

* [Pro Git branching models](http://git-scm.com/book/ch3-4.html)
* [Git-flow branching model](http://nvie.com/posts/a-successful-git-branching-model/) (with [the associated gitflow tool](https://github.com/nvie/gitflow))
* [Gitworkflows man page](http://jk.gs/gitworkflows.html)
* [A Git Workflow for Agile Teams](http://reinh.com/blog/2009/03/02/a-git-workflow-for-agile-teams.html)
* [What git branching models actually work](http://stackoverflow.com/questions/2621610/what-git-branching-models-actually-work)
* [Our New Git Branching Model](http://blogs.remobjects.com/blogs/mh/2011/08/25/p2940)
* [Branch-per-Feature](http://dymitruk.com/blog/2012/02/05/branch-per-feature/)
* [Who Needs Process](http://widgetsandshit.com/teddziuba/2011/12/process.html)
* [Atlassian page on comparing workflows](https://www.atlassian.com/git/tutorials/comparing-workflows/)

However, also understand that everyone already has an implicit private branch due to their cloned repository: they can do work locally, do a <code>git pull --rebase</code> when they are done, perform final testing, and then push their work out. If you run into a situation where you might need the benefits of a feature branch before you are done, you can even retroactively commit&branch then optionally reset your primary branch back to @{u}. Once you push you lose that ability.

Some people have been very successful with just master and $RELEASE branches ($RELEASE branch for QA and polishing, master for features, specific to each released version.) Other people have been very successful with many feature branches, integration branches, QA, and release branches. The faster the release cycle and the more experimental the changes, the more branches will be useful—continuous releases or large refactoring project seem to suggest larger numbers of branches (note the number of branches is the tail, not the dog: more branches will not make you release faster).

The importance of some of the questions I asked may not be immediately obvious. For example, how does having work which needs to be updated in multiple distinct long-lived branches affect branch workflow? Well, you may want to try to have a "core" branch which these other branches diverge from, and then have your feature/bugfix branches involving these multiple branches come off of the lowest-common-merge-base (LCMB) for these long-lived branches. This way, you make your change (potentially merge your feature branch back into the "core" branch), and then merge the "core" branch back into all of the other long-lived branches. This avoids the dreaded [cherry-pick workflow](http://dan.bravender.net/2011/10/20/Why_cherry-picking_should_not_be_part_of_a_normal_git_workflow.html).

Branch naming conventions are also often overlooked. You must have conventions for naming release branches, integration branches, QA branches, feature branches (if applicable), tactical branches, team branches, user branches, etc. Also, if you use share repositories with other projects/groups, you probably will need a way to disambiguate your branches from their branches. Don't be afraid of "/" in the branch name when appropriate (but do be afraid of using a remote's name as a directory component of a branch name, or correspondingly naming a remote after a branch name or directory component).

&nbsp;&nbsp;&nbsp;&nbsp;Distributed workflows
---------------------------------------------

Answering the following questions helps you choose a distributed workflow:

* Who is allowed to publish to the master repository?
* What is the process between a developer finishing coding and the code being released to the end-user?
* Are there distinct groups that work on distinct sections of the codebase and only integrate at epochs? (Outsourcing)
* Is everyone inside the same administrative domain?

See the following references for more information on distributed workflows.

* [Pro Git distributed models](http://progit.org/book/ch5-1.html)
* [Gitworkflows man page](http://jk.gs/gitworkflows.html)

Cathedrals (traditional corporate development models) often want to have the one true centralized repository. Bazaars (linux, and the Github-promoted workflow) often want to have many repositories with some method to notify a higher authority that you have work to integrate (pull requests).

However, even a traditional corporate centralized development model, don't forbid self-organized teams to create their own repositories for their own tactical reasons.

&nbsp;&nbsp;&nbsp;&nbsp;Release tagging
---------------------------------------

Choosing your release workflow (how to get the code to the customer) is another important decision. You should have already considered most of the issues when going over the branching and distributed workflow above, but less obviously, it may affect how and when you perform tagging, and specifically the name of the tag you use.

It is _highly_ recommended when you release something you tag it. However, tags should be treated as immutable once you push. Well, that only makes sense, you might think to yourself, but consider this: five minutes after everyone has signed off on the 2.0 release, it has been tagged Frobber_Release_2.0 and pushed, but before any customer has seen the resulting product someone discovers a show-stopper. What do you do? Do you skip release 2.0 and tag 2.0.1? Do you do a take-back and go to every repo of every developer and delete the 2.0 tag?

Two ideas for your consideration. Instead of a release tag, use a release branch with the marketing name (and then stop committing to that branch after release, disabling write access to it in [Gitlab](https://about.gitlab.com/2014/11/26/keeping-your-code-protected/)). Another idea, use an internal tag name that is not directly derived from the version number that marketing wishes to declare to the outside world. The problem with the branch idea is that if you cannot (or forget to) disable write access then someone might accidentally commit to that branch, leading to confusion about what was actually released to the customer. The problem with the tag idea is that you need to remember what the final shipped tag name is, independent from the release name. However, if you use both techniques, they cover for each other's disadvantages. In any case, using either technique will be better than using marketing-version tags (as I know from experience).

&nbsp;&nbsp;&nbsp;&nbsp;Security model
--------------------------------------

You might ask why security is not a top level item and is near the end of the workflow section. Well that is because in an ideal world your security should support your workflow not be an impediment to it.

For instance, did you decide certain branches should only have certain people being allowed to access it? Did you decide that certain repositories should only have certain people able to access/write to them?

While git allows users to set up many different types of access control, access methods, and the like; the best for most deployments might be to set up a centralized git master repository to provide fine grained access control with ssh based authentication and encryption.

Of course, security is more than access control. It is also assurance that what you release is what was written by the people it should be written by, and what was tested. Git provides you this for free, but certain formal users may wish to use signed tags. Watch for signed pushes in a future version of git.