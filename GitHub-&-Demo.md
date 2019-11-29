## Pushing the latest services/changes to Demo environment

Pull the changes from upstream. Your master needs to be up to date.

`$ git fetch --all` and `$ git pull`

On the Demo branch, copy the commit hashes to a scratch file.

Reset the head to master (i.e. the latest changes)

`$ git reset --hard origin/master`

Cherry-pick any changes on Demo (possibly required for legacy deployment). 

Push the changes to the remote repository:

`$ git push origin +demo`