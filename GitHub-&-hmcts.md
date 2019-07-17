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