# Jenkins pipeline setup guide

*This page is under construction, more information will be added as time goes by.*

This page will walk you through how to setup a simple CI/CD pipeline.

Contents
--------

[CI/CD (Continuous Delivery)](#cicd-continuous-delivery)

--------------------------------

### CI/CD (Continuous Delivery)

[Continuous Delivery](https://www.continuousdelivery.com) is a software engineering approach in which **continuous integration**, **automated testing** and **automated deployment** capabilities allow software to be developed and [deployed rapidly](https://about.gitlab.com/2016/07/21/release-early-release-often/), reliably and repeatedly with minimal human intervention. Still, the deployment to production is defined strategically and **triggered manually**.

<pre>
Continuous Delivery: TEST - BUILD - 👆 - DEPLOY
</pre>

[Mozilla Firefox](https://quality.mozilla.org/2014/10/continuous-delivery-a-generic-plan/) and [Envato](http://www.slideshare.net/johnpviner/bank-west-10-deploys-a-day-at-envato-published) are good examples of Continuous Delivery. They both get their product **deployed to production** as soon as it's ready with as little human intervention as possible.

Here's a Jenkinsfile that contains a sample `Continuous Delivery` pipeline:


```groovy
#!/usr/bin/env groovy

/*
 * This Jenkinsfile is intended to run on https://jenkins.covisintrnd.com.
 * It makes assumptions about plugins being installed, labels mapping to nodes that can build what is needed, etc.
 *
 * The required labels are "java" and "docker" - "java" would be any node that can run Java builds. It doesn't need
 * to have Java installed, but some setups may have nodes that shouldn't have heavier builds running on them, so we
 * make this explicit. The "docker" node would be any node with docker installed.
 */

// TEST FLAG - to make it easier to turn on/off unit tests for speeding up access to later stuff.
def runTests 		= true;
def testFlag        = runTests ? '-Dmaven.test.failure.ignore=true' : '-DskipTests';

def version() {
	def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
	matcher ? matcher[0][1] : null
}
// AAId = Application Artifact Id
def AAId() {
	def matcher = readFile('pom.xml') =~ '<artifactId>(.+)</artifactId>'
	matcher ? matcher[0][1] : null
}

def running(gitlabBuildName) {
	updateGitlabCommitStatus(name: "${gitlabBuildName}", state: 'running')
}

def success(gitlabBuildName) {
	updateGitlabCommitStatus(name: "${gitlabBuildName}", state: 'success')
}

def failure(gitlabBuildName) {
	updateGitlabCommitStatus(name: "${gitlabBuildName}", state: 'failed')
}

pipeline {
	// The following configures the GitLab connection and triggers the job on a push to GitLab.
    agent any
    options {
    	gitLabConnection('Covisint Gitlab');
    	timeout(time: 1, unit: 'HOURS'); // Time out for the pipeline
    }

    tools {
    	maven 'Maven 3.3.9'
    }

	triggers {
		gitlab(
			triggerOnPush: true, 
			triggerOnMergeRequest: true,
			triggerOpenMergeRequestOnPush: "both",
			triggerOnNoteRequest: true,
			noteRegex: "Jenkins please retry a build",
			skipWorkInProgressMergeRequest: true,
			ciSkip: false,
			setBuildDescription: true,
			addNoteOnMergeRequest: true,
			addCiMessage: true,
			addVoteOnMergeRequest: true,
			acceptMergeRequestOnSuccess: true,
			branchFilterType: "All",
			targetBranchRegex: "master",
			includeBranchesSpec: "master",
			excludeBranchesSpec: "",
			//secretToken: "8758c7e29dc90dc3e32b7efe9b4c10a1"
		)
	}

    environment {
    	APPLICATION_NAME	= 'OrientDB Monitoring';
    	CREDENTIALS_ID		= 'e379691b-fb37-4512-be0a-c246340e8b41';
    	MAVEN_NAME			= 'Maven 3.3.9';
    	ORIENTDB_HOSTNAME	= '10.96.15.0';
    	ORIENTDB_USER		= 'root';
    	ORIENTDB_PASS		= 'c0visintidm48076';
    }
    
    // triggers {
    //     gitlab(triggerOnPush: true, triggerOnMergeRequest: true, branchFilterType: 'All')
    // }
    stages {
		stage( 'Checkout SCM' ) {
			agent {
				node {
					label 'jdk8-maven3'
				}
			}
			steps {
				checkout(changelog: true, poll: true,
					scm: [$class: 'GitSCM', 
							branches: [
								[
									name: '**'
								]
							],
							browser: [$class: 'GitLab', repoUrl: 'https://git.covisintrnd.com', version: '9.1'],
							doGenerateSubmoduleConfigurations: false,
							// Delete workspace before the job starts.
							extensions: [
									[
										$class: 'WipeWorkspace'
									]
								],
							submoduleCfg: [],
							userRemoteConfigs: [
													[
														credentialsId: "${CREDENTIALS_ID}", 
														name: 'origin', refspec: '+refs/pull/*:refs/remotes/origin/*', 
														url: 'git@git.covisintrnd.com:developer-services/sample-pipeline.git'
													]
												]
							]);
			}
		}
			
		// Now build the application.
		stage( "Build application" ) { 
			agent {
				node {
					label 'jdk8-maven3'
				}
			}
			steps {
				gitlabBuilds(builds: ["Build", "Code quality"]) {
					sh "mvn -Pdebug -U clean install ${testFlag} -V -B"
				}
			}
			post {
				success {
					running('Code quality');
					withSonarQubeEnv('Sonar') {
						sh "mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.2:sonar"
					}
					success('Build');
					success('Code quality');
				}
				failure {
					failure('Build');
					failure('Code quality');
				}
			}
		}	

		// Run application to test it out.
	    stage("Test compiled application") {
	    	agent {
				node {
					label 'jdk8-maven3'
				}
			}
			steps {
				gitlabBuilds(builds: ["Test application"]) {
		    		script {
						def appArtifactId	= AAId()
						def appVersion		= version()
			    		def workspace 		= pwd()
			    		sh( "java -DHOSTNAME=${ORIENTDB_HOSTNAME} -DUSERID=${ORIENTDB_USER} -DPASSWORD=${ORIENTDB_PASS} -jar ${workspace}/target/${appArtifactId}-${appVersion}.jar" );
		    		}
		    	}
			}
			post {
				success {
					success('Test application');
					acceptGitLabMR mergeCommitMessage: 'Building the application and testing the application succeeded!'
					//addGitLabMRComment comment: 'Building the application and testing the application succeeded!' currentBuild.result == 'SUCCESS' ? ':+1:' : ':-1:'
				}
			}
		}
	}
}
```