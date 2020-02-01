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