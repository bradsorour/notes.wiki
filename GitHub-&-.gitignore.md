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

## Remove .DS_Store files from Git repository

Remove existing files from the repository by running the command from the root folder:

`$ find . -name .DS_Store -print0 | xargs -0 git rm -f --ignore-unmatch`

Add the line `.DS_Store` to the file _.gitignore_, which can be found at the top level of your repository (or created if it isn't there already). 

You can do this easily with this command in the top directory

`$ echo .DS_Store >> .gitignore`

Then

`$ git add .gitignore`

`$ git commit -m "DS_Store banished"`
