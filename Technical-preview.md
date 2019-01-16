Whole solution is mostly based on popular Ola Hallengren’s maintenance procedures (visit here for more details https://ola.hallengren.com/). Olla’s procedures have been modified so as to fit needs described in standard specified in our team. Script is creating maintenance jobs as its main objection. All tasks performed on the target SQL Server instance are listed below.

Script perform following stuff:
* create OH procedures in master database
* create and drop helper procedures in master database
* create SQL Agent jobs (full backup, differential backup, log backup, integrity check and index optimize, recycle error log)
* schedule SQL Agent jobs based on agreed standard times
* rename maintenance job syspolicy_purge_history
* optimize tempdb according to best practices (this is optional)
* change initial size and Autogrowth on model and tempdb database based on our agreed standard

Some of above described actions are not executed automatically but can be fired by changing input parameters, for more info see section Deployment

All important info also included in script header, containing also some short update history.

![deployment script header](img/deployment%20script%20header.png)