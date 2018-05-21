## When to use script
Use `git_start` initialize git on a server.

This should be done after rolling a site live on the server.

***

## Function call
`git_start`

***

## List of commands run by script
1. `git init` Initializes git and creates a .git directory
1. `touch .gitignore` Creates a .gitignore file.
1. `echo $'.well-known/\n.well-known/**\ndev/\ndev/**\nnew/\nnew/**\nold/\nold/**\ncgi-bin/\ncgi-bin/**\n.ftpquota\n.database.sh\n.htaccess\n*.key\nwp-config.php\ncms/expressionengine/config/database.php' > .gitignore` Echoes a list of files into .gitignore
1. `git status` Shows the status of git.

## Next steps
If the git status looks correct and isn't including any files that shouldn't be included, run:

1. `git add --all` Adds all the files listed in the status to the branch
1. `git commit -m "Initial commit"` This commits the files to the branch, with the message "Initial commit"
1. Most likely, you will want to run [git_dev](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_dev)

***

## List of files ignored:

* .well-known/
* .well-known/**
* dev/
* dev/**
* new/
* new/**
* old/
* old/**
* cgi-bin/
* cgi-bin/**
* .ftpquota
* .database.sh
* .htaccess
* *.key
* wp-config.php
* cms/expressionengine/config/database.php

***

## Link to file on GitHub
https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L27
