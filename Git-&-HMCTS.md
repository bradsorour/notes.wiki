The current feature branch contains a merge commit (we are trying to avoid ~ makes the logs untidy).

## To Fix:

- Checkout the master branch and create a new feature branch with the changes.
- Run the e2e tests against the master to ensure working correctly.


***


### 1. Checkout master 'ia-ccd-e2e-tests'
`$ git pull --ff-only`
		
### 2. Create a new local feature branch 'RIA-1540-1544-overview-tabs'
Ensure the feature branch includes the Jira ticket name

`$ git checkout -b RIA-1540-1544-overview-tabs`
	

_Go ahead and make changes as per 'feature/RIA-1540-1544-overview_tabs'_

	
### 3. Run the end to end tests
`$ yarn e2e --cucumberOpts.tags=@case-progression`
		
### 4. Add a new remote for this branch
`$ git remote add origin/RIA-1540-1544-overview-tabs RIA-1540-1544-overview-tabs`
		
### 5. Push changes from my commit into my branch
`$ git push origin RIA-1540-1544-overview-tabs`
		
### 6. Create a PR (pull request) in GitHub


***

### Make sure of the following:

1. Ensure that the `commit -m "message"` contains the Jira ticket name _and a meaningful message of the changes committed!_ 
2. Ensure that the GitHub PR (Pull Request) name has the Jira ticket name in front
3. When putting the story into code review, put the GitHub PR link in the Jira ticket (in the comments section)

***

## Pushing the latest services/changes to Demo environment

### On master branch

Pull the changes from upstream. Your master needs to be up to date.

`$ git fetch --all` 

and

`$ git pull`

Make a copy of the commit hashes (for reference).

### On demo branch (for ia-case-api only)

Make a copy of the hashes (for reference).

Reset the head to master to effect the latest changes on master.

`$ git reset --hard origin/master`

Cherry-pick any changes on Demo (if required) that may be required for legacy deployment. 

Push the changes to the remote repository:

`$ git push origin +demo`

### On switch-for-demo branch (for ia-case-notifications and ia-case-documents)

Make a copy of the hashes (for reference).

Reset the head to master to effect the latest changes on master.

`$ git reset --hard origin/master`

Cherry-pick the changes on switch-for-demo that is required for Jenkinsfile below. 

Push the changes to the remote repository:

`$ git push origin +switch-for-demo`

Switch to the demo repository:

`$ git checkout demo`

Reset the head to switch-for-demo to effect the latest changes on demo.

`$ git reset --hard origin/switch-for-demo`

### (updated Jenkinsfile_CNP file)

Ensure that Jenkinsfile_CNP is edited with the following:

```
withPipeline(type, product, component) {
    enableDockerBuild()
    installCharts()

    if ("demo"  != "${env.BRANCH_NAME}") {
        enableAksStagingDeployment()
        disableLegacyDeployment()
    }
    loadVaultSecrets(secrets)
    ...

```