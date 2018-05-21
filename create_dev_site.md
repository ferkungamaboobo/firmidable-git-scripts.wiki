## When to use script
Use `create_dev_site` to copy a site into a new directory called dev below the current directory.

This can be used to quickly make a dev site, but does not use git.

This is included in the scripts as a corollary to [roll_live](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/roll_live/), but probably shouldn't be used for most situations.

***

## Function call
`create_dev_site`

***

## List of commands run by script
1. `rync -r --exclude='/dev/' * dev/` Recursively archive the directory, excluding any directories called "dev", into a directory dev.

***

## Link to file on GitHub
https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L11
