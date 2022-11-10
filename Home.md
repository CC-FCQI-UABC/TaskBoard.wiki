# Welcome to the TaskBoard wiki!

TaskBoard is a Task Board Agent-Based Model programmed in NetLogo.

## WHAT IS IT?

The model aims to illustrate how employees perform a project execution, visualize the task's processing, and depict the Burndown Chart, which integrates the description of the work to do (scope), the deadlines for its execution (schedule), and the calculation of its costs and the resources required for its implementation (cost). 

Specifically, we are addressing the following questions: How do the execution delays or advances impact project behavior? How does the task board illustrate the employees' work capacity? Can managers make reasonable decisions regardless of why workers cause delays or produce overruns in their assignments? 

To consider our model realistic enough for its purpose, we use the following patterns: The model addresses classic problems of Project Management (PM). It plays the typical task board where workers are assigned to complete a task backlog in project performance. Workers could delay or advance in the task execution, and we calculate Burndown Chart and visualize the project behavior in a task board. 

## HOW IT WORKS

The model includes the following entities: task and employee. The workspaces and the task board are spatial and temporal resolution and extent.

In the model, agents represent employees executing tasks in a simple, agile production system. Each agent takes a job from the backlog and performs it in the set time. The interface displays employees and tasks on a Kanban-like task board. To-do tasks are in the red card column, jobs in progress are in the yellow card column, and completed tasks are in the green card column.

The most critical processes of the model, which we repeated every step, are: firstly, the employee picks tasks from the to-do backlog. Then the employee moves assignments to the in-progress queue. Finally, the employee achieves and carries tasks to the done cue.

The most important design concepts of the model are a task backlog, a task board, and players (or employees).

1. The task backlog is a task backlog (to-do column) that requires individuals to complete it. The task board is task states portrayed on a task board to visualize the project's advancement.
1. The players or employees must take as many as permitted tasks from the "to-do" queue and deliver them to the "done" cue in the panel. While a player is working on an assignment, he must keep the assignment tag in the "in-progress" column.
1. The cost and schedule plan has a task-planned cost in hours and start-finish time, but the worker could delay or advance in completing the job, or environmental situations could increase and decrease the final cost. 
1. The Burndown Chart depicts the processing of the task in the project execution.

## HOW TO USE IT

### Setup

  1. First, establish the number of employees involved and the number of tasks to perform on the project.
  2. Second, the setup procedure will generate the number of tasks selected with random units of effort with values between 1 and 10 and the desired set of employees.
  3. Third, establish the probability that a task will be late and the probability that it will be ahead. For an ideal scenario, the chance is zero in both cases.
  4. Finally, decide how many tasks each worker will be able to execute simultaneously. The budget at completion is the sum of all the story points or units of effort defined for each job.
