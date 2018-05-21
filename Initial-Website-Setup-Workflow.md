## Workflow Usage
This workflow is to show how to create a new dev site using the git scripts.

***

## Workflow Steps

1. Add Files to Live Site
1. If site is a database site, upload the database to the live site
1. If site is a database site, create a [.database.sh](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/.database.sh) file
1. Run [git_start](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_start)
1. If site is a database site, run [db_pull](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/db_pull)
1. Run `git add -all`
1. Run `git commit -m "Initial Commit"`
1. If site is a database site, create the dev database in cPanel
1. Run [git_dev](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_dev)
1. Ensure dev and live sites resolve. Make edits to dev site as needed. 

***

## Workflow Image
![Website Initial Setup Workflow](https://www.lucidchart.com/publicSegments/view/ed47a277-0209-412d-93dc-872c9a20622b/image.jpeg)