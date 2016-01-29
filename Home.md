Use this solution as a template to create a windows (console) application. The application, "a job", is made up of plugins that you create. This is starting point for your job type application.

###Goals
1. Do not repeat ourselves.  "Stay ~~thirsty~~ [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) my friends!" 
1. Organize what tends to become unorganized overtime in a system.
1. Provide a nearly-ready solution so we can get our work it done faster.

###For the "Why" people?   
* Why not use scripting! We write C# and have an established environment.  
  * No need to [clutter](https://www.google.com/search?q=clutter+and+stress) the environment.  
  * No need to make our environment more [expensive to maintain](https://www.google.com/search?q=Frequently+Forgotten+Fundamental+Facts+about+Software+Engineering).  Allowing them to pay us more money!
* Why isn't this a service and contain a scheduler!  Why recreate the wheel! There are already scheduling applications; some mandated by your organization or by convention. Whether you use [Control-M](http://www.bmc.com/it-solutions/control-m.html) or [Windows Task Manager](https://en.wikipedia.org/wiki/Task_Manager_(Windows)) this application is of value.  

###How do I use this solution?
1. Change name-spaces, project names and assembly names to suite your standards.
1. Create command projects like the Hello World command project. Make sure it contains the following.
  * A class that inherits ```common.BaseCommand```; it implements ['ICommand'](https://en.wikipedia.org/wiki/Command_pattern).
  * A class inheriting from ninject module that loads one or more command objects.
  Also make sure to name the assembly so that it gets loaded.  Currently configured for ```ajob*.dll```. 
1. Create a [unit test](http://blog.codinghorror.com/i-pity-the-fool-who-doesnt-write-unit-tests/) project for each the command project. And [good unit tests](http://artofunittesting.com/storage/chapters/SampleChapter1.htm)!
1. Create a job configuration file (XML).  One job configuration file per job.  Many jobs in one solution.  It should be of the format ```{jobname}_job.xml```. Look at the `Job1_job.xml`.
1. Use a scheduler to execute the the job with the command ```supervisor.exe  Job1```.