## Create a new SSH Key for your GitHub profile
**This is required in order to push changes to the remote repositories.**

* Login to GitHub and go to `Profile → Settings → SSH and GPG keys`
* Create a new SSH Key
* Copy this key to here: `/Users/<user>/.ssh`

### Update the link to your remote repositories

Within GitHub, copy the link of the remote repo (using the 'clone or download' link, ensuring `Use SSH` option is selected).

Update your local repositories using the following command: 

`$ git remote set-url origin <copied repo url from github>`

Check that the remote repository url is now correct with the following command: 

`$ git remote -v`

The remote repository should have the following format:

```
origin git@github.com:hmcts/ia-ccd-e2e-tests.git (fetch)
origin git@github.com:hmcts/ia-ccd-e2e-tests.git (push)
```