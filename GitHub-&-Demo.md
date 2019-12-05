## Pushing the latest services/changes to Demo environment

### On master branch

Pull the changes from upstream. Your master needs to be up to date.

`$ git fetch --all` 

and

`$ git pull`

Make a copy of the commit hashes (for reference).

### On demo branch

Make a copy of the hashes (for reference).

Reset the head to master to effect the latest changes on master.

`$ git reset --hard origin/master`

Cherry-pick any changes on Demo (if required) that may be required for legacy deployment. 

Push the changes to the remote repository:

`$ git push origin +demo`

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

    after('functionalTest:preview') {
        steps.archiveArtifacts allowEmptyArchive: true, artifacts: '**/site/serenity/**/*'
    }

    after('functionalTest:aat') {
        steps.archiveArtifacts allowEmptyArchive: true, artifacts: '**/site/serenity/**/*'
    }

    enableSlackNotifications('#ia-tech')
}
```