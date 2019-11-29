## Pushing the latest services/changes to Demo environment

### On master branch

On the `master` branch, pull the changes from upstream. Your master needs to be up to date.

`$ git fetch --all` 

and

`$ git pull`

Make a copy of the hashes (for reference) using `$ git log`.

### On demo branch

On the `demo` branch, Make a copy of the hashes (for reference) using `$ git log`.

Reset the head to master (i.e. the latest changes)

`$ git reset --hard origin/master`

Cherry-pick any changes on Demo (possibly required for legacy deployment). 

Push the changes to the remote repository:

`$ git push origin +demo`