## Untrack files already added to git repository based on .gitignore.

[http://www.codeblocq.com/2016/01/Untrack-files-already-added-to-git-repository-based-on-gitignore/](http://www.codeblocq.com/2016/01/Untrack-files-already-added-to-git-repository-based-on-gitignore/)

Let’s say you have already added/committed some files to your git repository and you then add them to your .gitignore; these files will still be present in your repository index. This is how you get rid of them. 

### 1. Commit all your changes, including your .gitignore file
`Run through the normal chain of command`

### 2. Remove everything from the repository 
`$ git rm -r --cached .`

### 3. Re add everything
`$ git add .`

### 4. Commit
`$ git commit -m ".gitignore fix"`

### 5. Push
`$ git push`
