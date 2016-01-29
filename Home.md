###What is this?
In every system I worked there is a need for a scheduled job.  Over time the jobs get developed in many ways; the diverse implementations makes a mess.  Often I work on new development and I get the chance to set a design precedent. Considering maintenance over time and organizational factors I have settled on an approach.  This approach grows and morphs but always has the basic job-step (command) design.

This GitHub project provides a template solution to create a windows (console) application.  Typically it is scheduled with Windows Task manager or an enterprise scheduling tool.  

I find every system different so I do not create a superset of job steps, i.e. extract data from a SQL Server.  This project provides a template for making a flexible and maintainable solution.

####How do I use this solution?
1. Change name-spaces, project names and assembly names to suite your standards.
1. Create command projects like the Hello World command project. Make sure it contains the following.
  * A class that inherits ```common.BaseCommand```; it implements ['ICommand'](https://en.wikipedia.org/wiki/Command_pattern).
  * A class inheriting from ninject module that loads one or more command objects.
  Also make sure to name the assembly so that it gets loaded.  Currently configured for ```ajob*.dll```. 
1. Create a [unit test](http://blog.codinghorror.com/i-pity-the-fool-who-doesnt-write-unit-tests/) project for each the command project. And [good unit tests](http://artofunittesting.com/storage/chapters/SampleChapter1.htm)!
1. Create a job configuration file (XML).  One job configuration file per job.  Many jobs in one solution.  It should be of the format ```{jobname}_job.xml```. Look at the `Job1_job.xml`.
1. Use a scheduler to execute the the job with the command ```supervisor.exe  Job1```.