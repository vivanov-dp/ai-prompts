# Junie prompts

## Plan a task

Create a detailed step-by-step plan to:

{
  ...
  ...
}

Write the plan to a .md document file in the `tasks` folder. 
Split the steps of the plan into logical self-contained stages, number them and order them so that they can be executed separately. 
The plan may contain only one stage if it's small enough.
Writing tests should be split between the stages - tests applicable to functionality introduced by a stage should be added at the end of that stage. 
A stage may contain no tests if it doesn't make sense.
Prepend every step with a checkbox so it can be marked when done.

Don't write any code yet, just write the plan  



## Execute stage of planned task

Analyze the document `tasks/....` and consider context stored at the of the file.
Perform the items listed under Stage ... and mark them as done.
Preserve context by adding it to the end of the file, so that you can read it back and continue working on the tasks in the future.

-----

Analyze the list of tasks in `tasks/auth-login.md` and consider context stored at the end of the file.
Determine the first stage that needs to be completed and perform it.
Preserve context by adding it to the end of the file and mention the number of the stage that was just completed, 
so that you can read it back and continue working on the tasks in the future.

------

Analyze the document `tasks/...` and perform the steps listed in stage ....
Update the document to mark the steps as done.
