## When to use script
Use `git_nuke_dev` to remove an active dev site from the server.

This can be used if a dev site wasn't made correctly.

***

## Function call
`git_nuke_dev`

***

## List of commands run by script
1. `cd ~/public_html` Move to the main index directory and master branch
1. `source dev/.database.sh` Source the dev site database.sh
1. `mysqldump -u "$DBUSER" -p"$DBPASS" --add-drop-table --no-data "$DBNAME" | grep ^DROP | mysql -u "$DBUSER" -p"$DBPASS" "$DBNAME"` Download an empty database with the same structure as the dev database and with drop-tables, grab only the "DROP TABLE" part of the database, then run only the DROP TABLE commands
1. `git worktree list` List all current worktrees - this should show 
1. `rm -rf dev/` Remove the dev directory
1. `git worktree prune` Remove worktrees for removed directories
1. `git branch -D dev` Remove the dev branch

***

## Link to file on GitHub
https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L221
