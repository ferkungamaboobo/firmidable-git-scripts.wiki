## When to use script

Use `db_dev` to copy the live database into a dev site database.

This is typically run as part of [git_dev](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_dev) but can be run on its own if it didn't run correctly as part of that script.

***

## Function call

`db_dev`

***
## Prerequisites

* A database that follows the naming format [ACCOUNT]_z_[LIVE_DB] created. We did not include creation of the database in the scripts due to permissions issues with cPanel.
* A [.database.sh](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/.database.sh) file in the index directory that has the right database login information.
* The dev directory to be a git worktree and branch.

## List of commands run by script

If there is no .database.sh, the script outputs a warning.
If there is no database in the naming format above, the script outputs an error.

1. `source .database.sh` Gets the index .database.sh
1. `mysqldump -u "$DBUSER" -p"$DBPASS" "$DBNAME" > dev/db_upload.sql` Downloads the main site's database to a temporary file.
1. `mysql -u "$DBUSER" -p"$DBPASS" "$DDNAME" < dev/db_upload.sql` Uploads the temporary file to the dev site database
1. `rm dev/db_upload.sql` Deletes the temporary file.
1. `touch dev/.database.sh` Creates a file on the dev site called .database.sh
1. `echo -e "DBUSER=\x22$DBUSER\x22\nDBPASS=\x22$DBPASS\x22\nDBNAME=\x22$DDNAME\x22\nDBPRFX=\x22$DBPRFX\x22\nSITEHM=\x22$SITEDM\x22" > dev/.database.sh` Echoes the contents of the dev .database.sh into the file.
1. `chmod 0660 dev/.database.sh` Changes the permissions of the dev .database.sh to not be accessible publicly.
1. `cd dev` Moves into the dev to change to the dev branch
1. `git update-index --add .database.sh` Adds the .database.sh to the git index so it can be taken out of the worktree.
1. `git update-index --skip-worktree .database.sh` Takes the .database.sh out of the worktree to make sure it's not rolled live when the branches are merged for a roll-live.

If there's a wp-config.php file, which is a test to see if the site is a WordPress site run the next two commands:
1. `mysql -u "$DBUSER" -p"$DBPASS" "$DDNAME" -e "UPDATE "$DBPRFX"options SET option_name='siteurl', option_value='$SITEDM' WHERE option_id = 1;"` Updates the siteurl listing in the _options table to dev.example.com
1. `mysql -u "$DBUSER" -p"$DBPASS" "$DDNAME" -e "UPDATE "$DBPRFX"options SET option_name='home', option_value='$SITEDM' WHERE option_id = 2;"` Updates the home listing in the _options table to dev.example.com

***

## Link to file on GitHub

https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L46
