## Workflow Usage
This workflow is to show how to complete a task using the shell scripts. This should be done for every task.

***

## Workflow Steps

1. Run `cd dev` to move into the dev site/branch
1. Run `git branch "Task_Number"` where the Task_Number is a snake_case version of the task number. This will create a new branch under the Dev Branch to track changes to.
1. Run `git checkout "Task_Number"` to move into the Task Branch.
1. Make changes on the site files and in the database to complete the task.
1. If the site's a database site, when done, run [db_pull](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/db_pull)
1. Run `git add -all`
1. Run `git commit -m "Task Name"` where the Task Name is a plain-language version of the task name.
1. Someone QA's the task!
1. If QA fails, fix the issues and repeat steps 5-7, adding "QA Fix" to the task name in your commit message.
1. When QA passes, run `git checkout dev` to move to the Dev Branch
1. Run `git merge "Task_Number"` to merge the tasks you worked on to the dev branch.
1. Run [git_roll_live](https://github.com/ferkungamaboobo/firmidable-git-scripts/wiki/git_roll_live)
1. If the site is ExpressionEngine, update the backend's General Config on the live site to make the site display only the live site.

***

## Workflow Image
![Task Workflow](https://www.lucidchart.com/publicSegments/view/00e7b189-642e-42e0-8dd9-2d6806fa940f/image.jpeg)