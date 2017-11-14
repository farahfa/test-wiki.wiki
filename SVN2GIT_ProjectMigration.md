# SVN to Git Project Migration

Content
-------
[Basic and common SVN to Git migration](#basic-and-common-svn-to-git-migration)
- [Prerequisites](#prerequisites)
- [Instructions](#instructions)
- [Errors You can Expect in step 2](#errors-you-can-expect-in-step-2)

[Advanced SVN to Git migration](#advanced-svn-to-git-migration)
- [Create a local staging directory](#create-a-local-staging-directory)
- [Initialise git svn](#initialise-git-svn)
 - [For a standard SVN layout](#for-a-standard-svn-layout)
 - [For a non-standard SVN layout](#for-a-non-standard-svn-layout)
- [Fetch from SVN to the staging repo](#fetch-from-svn-to-the-staging-repo)
- [Examine the staging repo](#examine-the-staging-repo)
- [Convert the SVN tags and branches to local Git tags and branches](#convert-the-svn-tags-and-branches-to-local-git-tags-and-branches)
 - [SVN branches](#svn-branches)
 - [SVN tags](#svn-tags)
- [Test pushing and cloning locally](#test-pushing-and-cloning-locally)
 - [Make a local bare Git repo](#make-a-local-bare-git-repo)
 - [Push to the test Git repo](#push-to-the-test-git-repo)
 - [Clone from the test Git repo](#clone-from-the-test-git-repo)
- [Push your staging repo to the real host](#push-your-staging-repo-to-the-real-host)
- [Cleanup](#cleanup)
 - [Remove the test remote](#remove-the-test-remote)
 - [Discard the test and clone repos](#discard-the-test-and-clone-repos)
 - [Either keep or delete the staging repo](#either-keep-or-delete-the-staging-repo)


### Basic and common SVN to Git migration
#### Prerequisites
You need to have the following installed on your machine:
1. GIT
2. SVN

#### Instructions

1. Download [Ldap Users file](http://git.covisintrnd.com/developer-services/covs-gitlab/blob/fc8eead3642f9f864c0624677ca073df93644491/ldap-users.txt) and store it on your local machine.
2. Use the following command to clone an SVN location to a local GIT repo.
   ```
   git svn clone --stdlayout --authors-file=/path/to/locally/stored/ldap-users.txt <SVN Repo Remote Location> <Git Repo Name>
   ```
   Example:
   ```
   git svn clone --stdlayout --authors-file=ldap-users.txt https://svn.dtw.covisint.com/svn/idm/oauth-service oauth-service
   ```
   In case your svn repository does follow the standard SVN layout of trunk, branches, tags you can use the below command to specify your layout
   ```
   git svn clone --trunk=/trunk --branches=/branches --tags=/tags --authors-file=/path/to/locally/stored/ldap-users.txt <SVN Repo Remote Location> <Git Repo Name>
   ```
   **Caution:** The time that this step takes depends on the size of your repository. It may take a few minutes or a few hours.

3. Once the clone is successful; it is just like any other local git repository. You can push it to any remote that you have access to.

#### Errors You can Expect in step 2

* **User not defined**
	
	If you are trying to clone a very old project its very possible that folks who contributed to that project are no longer in the company hence not present in LDAP. In such a case you will get a following error:
	```
	Author: nnema not defined in ```ldap-users.txt``` file
	```
	This says that an user ```nnema``` was present in the SVN history but not in the ```ldap-users.txt``` file.<br/>
	In such an event. Open your `ldap-user.txt` and append the following line:<br/>
	```nema=Old User <noreply@covisint.com>```<br/>
	And restart the process.

----------------------------------

### Advanced SVN to Git migration

#### Create a local staging directory

```
cd ~
mkdir staging
cd staging
```

The folder ```staging``` can be named anything, also it can be wherever you like, you can always move it later. The rest of this document assumes that this is your current directory.

#### Initialise ```git svn```

##### **For a standard SVN layout**

```
git svn init SVN_URL --stdlayout --prefix=svn/
```

Here SVN_URL is the fully qualified URL for the directory under which the standard, case-sensitive SVN directories trunk, branches and tags reside.

I highly recommend the option --prefix=svn/. It means that all the existing svn branches and tags will be prefixed with svn/, which helps prevent Git users from mistaking them for “native” Git branches and tags.

##### **For a non-standard SVN layout**

Suppose you had decided to depart from the standard and capitalise your “Trunk”, “Branches” and “Tags” dirs in SVN. No matter, we can use this:

```
git svn init SVN_URL -T Trunk -b Branches -t Tags --prefix=svn/
```

This syntax lets you describe any non-standard SVN layout. The -b and -t parts can be repeated as many times as necessary. See man git-svn for details.

###### **Optional: review the config**

```
git config --local --list
```

Among other output you will see a section like this:

```
svn-remote.svn.url=svn://svn.example.com
svn-remote.svn.fetch=some/path/trunk:refs/remotes/svn/trunk
svn-remote.svn.tags=some/path/tags/*:refs/remotes/svn/tags/*
```

Advanced users can tweak the config at this stage before performing the fetch.

#### Fetch from SVN to the staging repo

```
git svn fetch --authors-file=/path/to/locally/stored/ldap-users.txt
```

Depending on the size of the repo and your bandwith, this can take anything from a minute to some hours. This initial fetch is particularly slow because git svn has to do a lot of O(N^2) work to figure out and translate the history. Rest assured that subsequent fetches will be *dramatically* faster, mere seconds usually.

When this command at last completes, you will have a fully-fledged Git repo that you can examine with the command line or your preferred Git GUI. But resist the temptation to make any changes to it just yet.

#### Examine the staging repo

```
git status
```

You should see:

```
# On branch master
nothing to commit (working directory clean)
```

Now try:

```
git branch -a
```

You should see something like:

```
* master
  remotes/svn/tags/0.1.0
  remotes/svn/tags/0.2.0
  remotes/svn/tags/0.3.0
  remotes/svn/tags/0.4.0
  remotes/svn/trunk
```

Note that the SVN tags and branches (in this case there weren’t any branches) exist only as remote references. In the next section we’ll fix that up.

#### Convert the SVN tags and branches to local Git tags and branches

##### **SVN branches**

To convert the remote SVN branches to local Git branches, use:

```
for branch in `git branch -r | grep "branches/" | sed 's/ branches\///'`; do
  git branch $branch refs/remotes/$branch
done
```

##### **SVN tags**

Here it’s really a matter of taste and/or house policy whether you convert them to Git tags or Git branches, because in Git they’re much the same thing: bookmarks into Git’s directed acyclic graph of commit objects.

To convert the remote SVN tags to local Git **tags**, use:

```
for tag in `git branch -r | grep "tags/" | sed 's/ tags\///'`; do
  git tag -a -m"Converting SVN tags" $tag refs/remotes/$tag
done
```

To convert the remote SVN tags to local Git **branches**, use:

```
for tag in `git branch -r | grep "tags/" | sed 's/ tags\///'`; do
  git branch $tag refs/remotes/$tag
done
```

#### Test pushing and cloning locally

Before pushing to the real host, it would be wise to test things by pushing to a local Git repo and then cloning the result.

##### **Make a local bare Git repo**

In Git parlance, a ‘bare’ repo is one that has no working copy.

```
cd ~
mkdir test
cd test
git init --bare
```

You now have a bare repo at ```~/test```.

##### **Push to the test Git repo**

```
cd ~/staging
git remote add test `~/test`
git push --all test
git push --tags test
```

We put ```~/test``` in backquotes to expand it to an absolute path. If you’re giving an absolute path or a URL, omit the backquotes.

Despite its name, the ```--all``` option doesn’t push tags, so we have to push them separately.

##### **Clone from the test Git repo**

```
cd ~
mkdir aclone
cd aclone
git clone ~/test
```

There should now be a clone with a working copy in ```~/aclone/test```. Examine it and satisfy yourself that it’s all good. Assuming so, we can now go ahead and push to the real host.

#### Push your staging repo to the real host

```
cd ~/staging
git remote add origin REAL_HOST_URL
git push --all origin
git push --tags origin
```

#### Cleanup

##### **Remove the test remote**

```
cd ~/staging
git remote rm test
```

Now the staging repo has forgotten all about our ‘test’ remote.

##### **Discard the test and clone repos**

```
cd ~
rm -rf aclone
rm -rf test
```

##### **Either keep or delete the staging repo**

If you envisage any need to round-trip between Git and SVN, I strongly recommend keeping the staging repo as it will save you the very time-consuming initial ```git svn``` fetch.

If on the other hand you are certain that the SVN repo is end-of-life, you can delete the staging repo:

```
cd ~
rm -rf staging
```