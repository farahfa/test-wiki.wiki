# Jenkins Help Page

*This page is under construction, more information will be added as time goes by.*

Contents
--------
[Jenkins locations and URLs](#jenkins-locations-and-urls)

[Jenkins jobs naming scheme](#jenkins-jobs-naming-scheme)
   - [Non-prod](#non-prod)
   - [Prod](#prod)

[Basics on creating a job that interacts with Gitlab](#basics-on-creating-a-job-that-interacts-with-gitlab)
   - [Labels](#labels)
      - [Available labels](#available-labels)
   - [Checking out from multiple SCMs](#checking-out-from-multiple-scms)

[Guide to build a pipeline](#guide-to-build-a-pipeline)

[Exporting/Importing jobs from Jenkins](#exportingimporting-jobs-from-jenkins)
   - [Exporting jobs](#exporting-jobs)
   - [Importing jobs](#importing-jobs)
   - [More information](#more-information)

[Troubleshooting](#troubleshooting)

--------------------------

### Jenkins locations and URLs
   - [Main (NP)](https://jenkins.covisintrnd.com)
   - [US1 (Virginia Prod)](https://jenkins-eng.av.covisint.net)
   - [EU1 (Frankfurt Prod)](https://jenkins-eng.af.covisint.net)
   - [AP1 (China Prod)](https://jenkins-eng.cn.covisint.net)

### Jenkins jobs naming scheme

#### Non-prod:

For non-production (__and environment agnostic__) jobs, the naming scheme is as follows:

___Environment.team.pipelineDescription.branch(optional).projectName.miscellaneous(optional)___

Example: ``` Dev.eng-pst.unitTest.clog-proxy ```

Example with an optional miscellaneous name at the end: ``` Qa.eng-pst.intTest.branch.clog-proxy ```

___NOTE_____:__ _Notice the capital letter at the beginning of the Environment_.

___NOTE_____:__ _Those are the non-prod environments_:
   - ``` Build.***.***.*** ```
   - ``` Dev.***.***.*** ```
   - ``` Qa.***.***.*** ```
   - ``` Stg.***.***.*** ```

___NOTE_____:__ _Available Dev pipeline stages_:
   - ``` Dev.***.Build.*** ``` _(For jobs that's main part of the job is to simply build the project)_
   - ``` Build.*** ``` _(Same as above, but different format)_
   - ``` Dev.***.unitTest.*** ``` _(For jobs that's main part of the job is to do unit testing)_
   - ``` Dev.***.intTest.*** ``` _(For jobs that's main part of the job is to do integration testing)_
   - ``` Dev.***.allTests.*** ``` _(For jobs that's main part of the job is to do both unit testing and integration testing)_

___There will be more added soon, please check back later_____.__

#### Prod:

For production jobs, the naming scheme is similar to non-prod but with the addition of location (this is only used in [prod Jenkins](#jenkins-locations-and-urls)):

___Environment-location.team.pipelineStage.projectName___

Example(s): 

- ``` Us1-prod.eng-pst.Release.clog-proxy ```
- ``` Eu1-prod.eng-pst.Release.clog-proxy ```
- ``` Ap1-prod.eng-pst.Release.clog-proxy ```

___NOTE_____:__ _There are 2 locations to choose from as of today (03/05/17)_:
- _Us1 : US East_
- _Eu1 : Frankfurt_
- _Ap1 : China_

--------------------------

### Basics on creating a job that interacts with Gitlab
Please follow this [link](https://github.com/jenkinsci/gitlab-plugin/blob/master/README.md) to view the basics on creating a job that pulls a project from Gitlab and enables auto-building when a push is made onto a that particular project.

___IMPORTANT_____:__ _Make sure that you use the SSH link in gitlab to pull the project and_ ___not___ _the HTTP link_.

___IMPORTANT_____:__ _Also make sure you use Jenkins (SSH for Gitlab)_.

Your SCM should look something like this:

![Screen_Shot_2015-12-07_at_11.19.23_AM](/uploads/9e0512cb1a0be2dda9e4846315d84a85/Screen_Shot_2015-12-07_at_11.19.23_AM.png)

#### Labels
It's important to note that when you create a job that you enable "_Restrict where this project can be run_" as shown in Figure 1 otherwise your job won't build instead it will just be stuck in the build queue forever.

![labels1](/uploads/da9aba3265f57e197a1179e8768bf95d/labels1.png)

___Figure 1_:__ _By default "Restrict where this project can be run" is unchecked (shown above) this is what it would look like when checked (shown below)_.

<br><br>

___NOTE_____:__ _Due to a small bug in Jenkins you need to make sure there isn't an extra space at the end of the label as it will not recognize it properly (shown in Figure 1a). If you've configured it correctly you will see "__Label is serviced by no nodes and 1 cloud__" as shown in Figure 1b_.

![Labels2](/uploads/8d4fc3118f146919cf259afc02fc6dbd/Labels2.png)

___Figure 1a_:__ _Space in front of the label causes it not to recognize the label_.

<br><br>

![Labels3](/uploads/02ba9f8c8b797cdfd087da7bb5689c83/Labels3.png)

___Figure 1b_:__ _If the label is configured correctly you will see something similar to this_.

##### __Available labels__

- ``` jdk7-maven3 ``` _(Only for Java 7/Maven 3 projects)_
- ``` jdk8-maven3 ``` _(Only for Java 8/Maven 3 projects)_
- ``` jdk8-maven3-large ``` _(Same as ```jdk8-maven3``` but with larger amount of RAM_. __Use it__ ___ONLY___  __if your job is failing on ```jdk8-maven3``` due to insufficient memory___)_
- ``` jdk8-gradle ``` _(Only for Java 8/Gradle projects)_
- ``` jdk9-maven3 ``` _(Only for Java 9/Maven 3 projects)_
- ``` nodejs ``` _(Only for jobs that require NPM, Node.js, Bower, Grunt)_
- ``` aws-cli ``` _(Only for jobs that interacts with AWS Non-prod Virginia)_
- ``` dind-aws ``` _(Only for building docker images and uploading to AWS ECR in Non-prod Virginia)_
- ``` cf-buildpacks ``` _(Only for building java buildpacks)_
- ``` bosh-cli-docker ``` _(Only for BOSH CLI Docker related jobs)_
- ``` ansible ``` _(Only for Ansible deployment jobs)_
- ``` cf-cli ``` _(Only for jobs that require CF-CLI)_
- ``` rvm ``` _(Only for jobs that require Ruby; currently only Ruby `2.4.1` is installed)_

#### Checking out from multiple SCMs

You can check out from multiple SCMs and/or different repositories _(from Gitlab)_ by choosing __```Multiple SCMs```__ under the ```Source Code Management``` tab, and then you may add multiple SCMs from the ```Add SCM``` drop-down menu.

___IMPORTANT_____:__ _You must ```Check out to a sub-directory``` on all the consecutive checkouts in order to avoid overwriting the first checkout! You may do so by clicking on the ```Add``` drop-down menu that's located next to ```Additional Behaviours```_.



--------------------------

### Guide to build a pipeline

If you need guidance on how to build a pipeline, you may view the guide that contains a sample pipeline. To view the guide click [here](new-jenkins-pipeline-setup-help).

--------------------------

### Exporting/Importing jobs from Jenkins:

#### Exporting jobs:

```
curl –u username:password –s http://jenkins.covisintrnd.com/job/JOB_NAME/config.xml
```

#### Importing jobs:
If you want to use Jenkins REST APIs you can also create jobs using the downloaded ```config.xml``` file by doing the following:

```
curl -u username:password -X POST 'http://jenkins.covisintrnd.com/createItem?name=JOBNAME' --header "Content-Type: application/xml" -d @config.xml
```

___NOTE_____:__ _Use your LDAP username and password_.

___NOTE_____:__ _Change ``` JOBNAME ``` to something that follows the naming scheme shown [here](#jenkins-jobs-naming-scheme)_.

#### More information:
There are other scripts that can handle exporting multiple jobs at the same time, have a look [here](http://stackoverflow.com/questions/8424228/export-import-jobs-in-jenkins).

--------------------------

### Troubleshooting

#### Build stuck on Queue
If your job is stuck on "__Build Queue__" like shown in Figure 2 this is most likely due to not configuring the job to run on a specific [label](#labels).


![Sidebar](/uploads/1bc3df33734ee1cd54ab3f6185d1001e/Sidebar.png)

___Figure 2_:__ _Build Queue shown on Jenkins' main page (left) and inside the job's page (right)_.

#### "Correct access rights" error

If you get the following error in Jenkins while building:

```
GitLab: The project you were looking for could not be found.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

It usually means that you didn't add the Jenkins user to your group/repository.

<br><br>