## $ git log --format=online

Use the following to see a compressed view of the log.

`$ git log --format=online`

or

`git log -n 40 --oneline` to set the number of lines.

Will display in the git log in the compressed format:

```
821fd7d (HEAD -> RIA-2715-errors-logging-as-traces, origin/RIA-2715-errors-logging-as-traces) RIA-2715 errors logging as traces
41f36c9 (origin/master, origin/HEAD, master) RIA-2739: Sending notification to hearing centre (#329)
f67ae7b RIA-2558: Change of designated hearing centre handling. (#328)
0be4dad RIA-2833: `CHANGE_HEARING_CENTRE` event can now happen across more states. (#324)
65952b0 RIA-2558: Change of designated hearing centre handling. (#319)
```

## $ git reflog

Use the following command to give you a detailed git commit history:

`$ git reflog --pretty='%cd %h %gd %gs'`

It will give you a detailed list of commits like this:

```
Mon Nov 25 16:51:18 2019 +0000 d9ae37a HEAD@{0} rebase finished: returning to refs/heads/RIA-436-2087
Mon Nov 25 16:51:18 2019 +0000 d9ae37a HEAD@{1} rebase: RIA-436 submit hearing requirements feature flag
Mon Nov 25 11:15:56 2019 +0000 8935a5c HEAD@{2} rebase: checkout 8935a5c
Mon Nov 25 14:33:45 2019 +0000 667f945 HEAD@{3} rebase: updating HEAD
Mon Nov 25 14:33:45 2019 +0000 667f945 HEAD@{4} rebase: updating HEAD
Mon Nov 25 16:46:26 2019 +0000 1e39ce4 HEAD@{5} commit: updated merge
Mon Nov 25 11:15:27 2019 +0000 a408740 HEAD@{6} rebase: checkout a408740
```

You can then rebase off a particular commit hash, like this:

`$ git rebase d9ae37a` 

After resolving any conflicts, you will then run the command:

`$ git rebase --continue`

Follow this up with a forced push:

`$ git push origin +RIA-436-2087`