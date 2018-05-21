## When to use script

Use `db_pull` to copy the "important" tables from the current database to a file called "db.sql" so it can be tracked in git.

This is run after completing work within a task branch.

***

## Function call

`db_pull`

***
## Prerequisites

* A [.database.sh](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/.database.sh) file that has the right database login information.
* If you're using this as part of a regular task, you ought to be opn a task-level branch under the dev branch.

## List of commands run by script

If the site is a WordPress site:

1. `mysqldump -u "$DBUSER" -p"$DBPASS" "$DBNAME" "$DBPRFX"postmeta "$DBPRFX"posts "$DBPRFX"terms "$DBPRFX"termmeta "$DBPRFX"term_relationships "$DBPRFX"term_taxonomy "$DBPRFX"options > db.sql` Pulls "important" tables for WordPress and saves them as a file in the current directory.

If the site is an ExpressionEngine 2 site:

1. `mysqldump -u "$DBUSER" -p"$DBPASS" "$DBNAME" exp_channels exp_channel_data exp_channel_fields exp_channel_titles exp_seolite_content exp_sites exp_snippets exp_structure exp_templates exp_template_groups > db.sql` Pulls "important" tables for ExpressionEngine 2 and saves them as a file in the current directory.

## Next steps

If you are using `db_pull` as part of a regular task and in a task-level branch:

1. `git add --all` to add all changed files to the git branch.
1. `git commit -m "[TASK_NAME]" to commit those changed files into a git commit
1. If QA passes, `git checkout dev` to move into the dev site branch
1. Then `git merge "Task_1.2.3.4"` to merge file changes into the dev branch
1. [git_roll_live](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_roll_live) to merge the dev and live branches.

Learn more about the Task Workflow on the wiki page.

***

## List of database tables pulled

If site is WordPress:

* _postmeta
* _posts
* _terms
* _termmeta
* _term_relationships
* _term_taxonomy
* _options

If site is ExpressionEngine 2:

* exp_channels
* exp_channel_data
* exp_channel_fields
* exp_channel_titles
* exp_seolite_content
* exp_sites exp_snippets
* exp_structure
* exp_templates
* exp_template_groups

***

## Link to file on GitHub

https://github.com/ferkungamaboobo/firmidable-git-scripts/blob/master/custom.sh#L174
