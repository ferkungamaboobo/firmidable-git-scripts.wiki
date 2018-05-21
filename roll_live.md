## When to use script
Use `roll_live` to copy a site from one directory up into the live site directory.

This can be used to roll a new site live from the "new" directory. This does not interact with git.

***

## Function call
`roll_live`

***

## List of commands run by script
1. `cp -pur * ../` Recursively copy everything in the directory and move it to the directory above this one if the file is newer than any file with the same name, preserving permissions.

***

## Link to file on GitHub
https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L19
