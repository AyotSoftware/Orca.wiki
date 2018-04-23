Some years ago I was working at a large company and part of my role as a development team lead was to manage the projects on which we were working, using Gantt chart tools like Microsoft Project. An issue soon became apparent. Other people were dependent on my project, and I was dependent on other projects, in order to complete any particular release.  This was not really handled by existing project management software.

What I envisaged was a system in which a project can include sub-projects (which may already exist, or be created as needed). These sub-projects can be delegated to other people to manage (eg the lead of another team). The details of a sub project can be hidden from the projects in which it is included, with just rolled-up progress being visible.

People are collected into teams; teams and/or individuals can be assigned to a project.  A person can be assigned to multiple projects in which case their work can be apportioned to each project, causing lower priority projects to be extended or even paused.  

Holidays can be entered as another project and time off given 100% of the person's time, pausing all other work until they return.  These data could also be taken directly from the company's holiday system.

When the actual duration of a task is entered, the start times of all dependent tasks are moved accordingly.

Another issue with project management is that data are often double entered. The project contains a task breakdown with estimates for each task, and then the actual duration of each task is used to track the project. Then each task is recorded in the bug tracker, together with estimates and time taken and completion status.

So the idea in Orca is that, rather than having our own backend database, we use Bugzilla, Jira, etc for the backend and our own database only where necessary. We enter data once, either through the Gantt chart or in the bug tracker - ideally this would be a two-way integration so that people can enter data through whichever interface they prefer.

A key feature must be to make it easy to compare estimated time to actual time, else there is no point in doing estimates!

I can already hear people screaming "But that's not Agile!". Yes, it is. In sprint-based projects you have a number of tasks that are to be completed in the sprint. In traditional project management, you have a series of milestones. The milestones are simply the ends of the sprints. The task breakdown is still required regardless of the project management model used.  And with schedule is still flexible as the project structure can be edited at any time.  It's just another way to visualise the work required in order to achieve the goal.