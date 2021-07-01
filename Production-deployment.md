## Deployment steps

1. Run **yarn validate** on _ia-case-api_ branch to check for new fields and breaking changes. An error here means we need to create an intermediate spreadsheet.
2. Notify _#ia-deployments_ channel in Slack

```
@here releasing <ticket number> for:
* ia-case-notifications-api
* ia-case-api
* ia-ccd-definitions
```

3. **Squash and merge** PR's in GitHub (according to merge order below) and check for green build in Jenkins
4. Check _#ia-tech_ channel in Slack to see if everything okay with merged PR's, K8 clusters
5. Post update message to _#ia-deployment_ channel
6. QA does post-release test in AAT before moving to 'Done'
7. Post final message to _#ia-deploymens_ channel

### PR merge order

Typically we deploy in the following order:

* ia-case-notifcations / ia-case-documents
* ia-case-api
* ia-ccd-definitions

It's okay to start from ia-case-api in some cases if there are not any new events (e.g. mostly refactoring). Try deploy the PR's so they are independent or at least there are no breaking changes.

**Note:** Only one feature can be deployed at a time (as we only have one pipeline). Before merging another feature, please allow QA enough time to confirm everything is working with the most recently deployed feature.

### Squash and merge

Always use "Squash and merge" for PR in GitHub and keep comments short.

### Green build

Once build is green, check if everything is okay in _#ia-tech_ channel in Slack. Every 15 min there are some notifications if anything is wrong. For example, currently AAT K8 clusters be out-of-sync, in which case we need to reach out to platform engineering to investigate.

We may need to check the pod logs in some cases.

## Intermediate spreadsheet

* In **ia-ccd-definitions** repository, take a look at Case Field tab only
* Add new field in CaseField.json (with correct FieldType) - don't worry about other tabs
* Run **yarn validate** again to check for no errors after adding new field
* Create new branch for intermediate spreadsheet (use full feature branch name)
* Create new PR and merge into master

## Notes

* For changes to **ia-ccd-definitions** only (i.e. no code changes) we can simply merge to master and wait for QA to upload spreadsheet (perform sanity check and give all clear). We do not need to check Slack, Jenkins, etc. in this instance. Once sanity check done, can post to _#ia-deployments_ channel that successfully imported into prod.

## Troubleshooting

* New events are okay. **If we change existing events we need to check them carefully for breaking changes. IMPORTANT: Look for new fields int AsylumCaseFieldDefinition - check these against CCD definitions file. Read is okay. Should not write to asylum case as this can cause breaking changes.**
* Same as above for CCD definitions
* Sometimes when the build does not start automatically in Jenkins, there is a need to start the build manually using the "Build now" link in Jenkins
* For viewing pod logs see [Using Containers in the Pipeline](https://tools.hmcts.net/confluence/display/CNP/Using+Containers+in+the+Pipeline#UsingContainersinthePipeline-GettingInformationaboutyourContainers)
* When changing values.yaml (e.g. new email address) there is a need to also update flux to have the same chart value. **Flux operator:** this is a job looking for docker containers in the docker registry.
* yarn validate does not cover dynamic variables. If ERROR for new fields, then need intermediate spreadsheet. For intermediate spreadsheet:
   a) Deploy intermediate definition (spreadsheet)
   b) Deploy code
   c) Deploy final definition (spreadsheet)

## Flux

* Deploy ia-case-notifications-api **first**, then flux
* Need to be sure notifications version is up-and-running in prod (~ 15min)
* Flux change will then trigger prod restart (after ~ 5min)
* **Importatnt:** In cnp-flux-config be sure to update the chart version in all 5 environments (under k8s folder): _aat, demo, perftest, ithc, prod_ 

## Pod Monitoring

In the _#aks-monitor-prod_ Slack channel you can run the `@BotKube get pods -n ia` BotKube command to see the production pods.

## Contacting Platform Engineering

In the _#rpe_ Slack channel, click the **Platform help request** shortcut to reach out to plaform engineering team.

Example of information to include in request ticket:

* prod-aks-01 cluster is out of sync
* **Issue Description:** We have got notifications on #ia-tech channel about prod cluster being out of sync
* **Analysis done so far:** After deployment cluster 01 is out of sync. Cluster 00 is okay and updated code version. I checked with BotKube that the pods haven't restarted for more than an hour.
