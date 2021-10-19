### How To Configure a Scheduled Task
1- On workstation01 (or whichever has your ping script on it), navigate to the search bar and type in "Administrative Tools". 

2- After clicking on administrative tools, navigate to the "Task Scheduler" tab (towards the bottom of the page).

3- When in task scheduler and select "Create Task" in the actions section of the page (right side).

4- To configure your task, do the following:

   * Edit name to "One Time Task"
   * In the triggers tab, edit the settings so that your script only runs five minutes for a day. 
   * In the actions tab, edit the settings so that your task runs a program. Select your ping file and click "ok" to save. 