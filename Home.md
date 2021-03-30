# Steps to deploy python scripts as Windows Tasks


Note, this guide is a work in progress.  
Last updated 2021/02/22.

This document outlines the steps to setup a Windows server to regularly schedule automation of a python script supporting ArcGIS Pro functions.


## prerequisites
* ArcGIS Pro is installed.  Python is setup by default with ArcGIS Pro.
* An account under which the script will be run is setup.  According to [this document I found online](https://techdocs.broadcom.com/us/en/ca-enterprise-software/intelligent-automation/workload-automation-system-agent/12-0/configuring/set-up-security/list-required-permissions-to-run-a-job-on-windows.html), the account will need the permissions ...
	* Act As A Part Of The Operating System
	* Access This Computer From The Network
	* Logon As A Service
	* Increases Quota or Adjust memory quotas for a process
	* Logon As A Batch Job
	* Log On Locally
	* Replace A Process Level Token

* For security, windows only allows assigning accounts to a task if the login account has at least the same privileges.  For this reason, the **Logon As a Batch Job** had to be assigned to the author's windows domain account before he could create assign another account to a task.

## Setup Steps 

**Add required libraries to the Python environment**

The steps below will be different if configuring the python environments that come with other versions of ArcGIS.  Consider using pip commands as the starting point for those other environments.

One way to configure the python environment that comes with ArcGIS Pro is as follows:
1. Open ArcGIS Pro, and then select Settings -> Python

2. If libraries need to be added, use a cloned python environment.  

	   A new install of ArcGIS Pro will have only the one default python 
	   environment called arcgis pro-py3, and that environment is locked 
	   down without any option of modifying the installed libraries.  

If new libraries are required then you must click [manage environments] and then clone the default python environment.  ArcGIS Pro can continue using its original python environment, and it won't affect the scheduled task using a cloned environment.  Once cloned, you can add to the installed libraries.  Take note of the path to the new environment as this will be needed later when creating the task.

	   Note:
	   During testing a bug appeared where once a library was added, it 
	   did not disappear from the list of libraries to be added, nor did 
	   it show up in the list of libraries that were added.  A refresh button 
	   is visible in the UI of the libraries management screen.  If this 
	   problem happens, click the refresh button and the list of installed 
	   vs available libraries will update.

**Setup the path environment variable for the service account.**

The service account that will run the python script will need to have its path include the location of the python executable. Steps to set this up are ...
1. Login as the service account to the machine that will execute the python script.
2. In the Windows start search textbook, type "environment variables" and select "Edit the system environment variables".  If you do not have administrative privileges, you will need to instead select "Edit environment variables for your account", which will take you to step 4 below.
3. In the "Advanced" tab of the "System Properties" dialog that shows up, click on the [Environment Variables ...] button.
4. In the "user variables for <account name>" section of the "Environment Variables" dialog, select "Path" and then the [Edit...] button.
5. Click [Edit] to update the path variable.  In order for python to work, you need to have three locations added:
a. the folder containing python.exe you setup above
b. the \lib\site-packages sub-folder, and
c. the \Scripts sub-folder.
As an example, the path of the Qa environment was changed to ...
%USERPROFILE%\AppData\Local\Microsoft\WindowsApps;C:\_dev\pythonEnvs\arcgispro-py3-clone-2-7;C:\_dev\pythonEnvs\arcgispro-py3-clone-2-7\Lib\site-packages;C:\_dev\pythonEnvs\arcgispro-py3-clone-2-7\Scripts



**Deploy the python script to a designated folder on the application server.**

Take note of the folder where the script is deployed, and this will be one of the configuration settings when creating the scheduled task.


**Create the Task in the Windows Task Scheduler Application.**

To create a new task in the task scheduler ...
1. press <Windows Button> + 'R' to open the run dialog.
2. Enter the command taskschd.msc
3. click on "Create Task" in the upper right.
4. Enter a name for the task
5. In the security options section, enter the name of the account the script will run under.  There is no prompting yet for the password, as that will happen later when the task scheduler dialog's [OK] button is pressed.
6. Also in the security options section, check on "Run whether user is logged in or not."
7. Select the trigger section.  Click on [New] to create a new trigger, and then select the schedule of when the task will regularly run, such as once every week on a certain day and time.
Enter a trigger for the time(s) when the script will be run.  
-- Tip: Make certain that the enabled checkbox is selected before exiting the "New Trigger" window.
8. Click on the "Actions" tab, and then click the [New ...] button to create a new action.
   1. Leave the default Action as "Start a Program"
   2. In the "Program/script" textbox, enter the path to the python environment followed by the '/' character and then python.exe.  Then add .\yourscript.py

	example: `C:\_dev\pythonEnvs\arcgispro-py3-clone\python.exe`

   3. In the "Add Arguments" section, add 
	`.\yourscriptname.py`

   4. In the "Start in" section, type the full path to the folder where the python file resides.


9. Test the Task.  This can be done by assigning a one time start time that is just a few minutes in the future.  
   * The standard output of the script will not be available.  Look to the data output of the script and to the "last run result" column of the main task scheduler UI to view the results of the task.
