## When to use script

Use `git_roll_live` to roll all parts of the dev site live and merge the dev branch into the live branch.

This is run after merging the task-level branch with the main dev branch.

***

## Function call

`git_roll_live`

***
## Prerequisites

* A dev branch with committed changes to it.

## List of commands run by script
1. `cd ~/public_html` Moves to index directory and master branch.
1. `git merge dev` Merges the dev branch into the master branch.
1. `source .database.sh` Grabs variables from the .database.sh file
1. `mysql -u "$DBUSER" -p"$DBPASS" "$DBNAME" < db.sql` Pushes the "important" database tables into the live database.

If the site is a WordPress site:
1. `mysql -u "$DBUSER" -p"$DBPASS" "$DBNAME" -e "UPDATE "$DBPRFX"options SET option_name='siteurl', option_value='$SITEHM' WHERE option_id = 1;"` Updates the siteurl to be the live site.
1. `mysql -u "$DBUSER" -p"$DBPASS" "$DBNAME" -e "UPDATE "$DBPRFX"options SET option_name='home', option_value='$SITEHM' WHERE option_id = 2;"` Updates the home to be the live site.

## Next steps
If the site is an ExpressionEngine site, please log into the backend of the live site to update the site URL so the site will resolve to the live site.

***

## Link to file on GitHub

https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L196