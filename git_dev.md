## When to use script

Use `git_dev` to create a dev site and a git branch for the dev site.

This should be run once, after [git_start](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_start)

***

## Function call

`db_dev`

***
## Prerequisites

* A git repository in the index directory.
* A database that follows the naming format [ACCOUNT]_z_[LIVE_DB] created. We did not include this in the scripts due to permissions issues with cPanel.
* A [.database.sh](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/.database.sh) file in the index directory that has the right database login information.
* A subdomain created for the dev site at dev.example.com, which uses /dev/ as its home directory

## List of commands run by script

This assumes the live site is a WordPress site, so the files referenced will be for WordPress
The script will do similar things for ExpressionEngine 2; please compare differences at https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L151

1. `git worktree add -b dev dev/` Creates a new git branch called "dev" in the dev directory, copying all files except the .gitignored files into that directory.
1. `chmod 0755 dev/` Changes the permissions for the dev directory to be accessible.
1. `chmod 0644 dev/index.php` Changes the permission for an index.php in the dev directory to be accessible.
1. `cp -p .htaccess dev/` Copies the .htaccess into the dev, preserving the permissions.
1. `cd dev/` Moves into the dev directory to enter the dev branch.
1. `git update-index --add .htaccess` Adds the .htaccess to the git index so it can be taken out of the worktree.
1. `git update-index --skip-worktree .htaccess` Takes the .htaccess out of the worktree to make sure it's not rolled live when the branches are merged for a roll-live.
1. `cd ../` Move back up into the index directory to enter back into the live branch.
1. [db_dev](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/db_dev)
1. `cp -p wp-config.php dev/` Copies the wp-config.php into the dev, preserving the permissions.
1. `sed -i "s/$DBNAME/$DDNAME/g" dev/wp-config.php` Updates the database name from the .database
1. `cd dev/` Moves into the dev directory to enter the dev branch.
1. `git update-index --add wp-config.php` Adds wp-config.php to the git index so it can be taken out of the worktree.
1. `git update-index --skip-worktree wp-config.php` Takes wp-config.php out of the worktree to make sure it's not rolled live when the branches are merged for a roll-live.
1. `cd ../` Move back up into the index directory to enter back into the live branch.

## Next steps

* Check to see that the dev site resolves. Most of the time it would be a .htaccess issue

***

## Link to file on GitHub

https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L105
