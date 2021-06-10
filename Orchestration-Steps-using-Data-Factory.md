# Incrementally Load New Files in Azure Data Factory by Looking Up Latest Modified Date in Destination Folder

This is a common business scenario, but it turns out that you have to do quite a bit of work in Azure Data factory to make it work. So the goal is to take a look at the destination folder, find the file with the latest modified date, and then use that date as the starting point for coming new files from the source folder.

* Use Get Metadata activity to make a list of all files in the Destination folder
* Use For Each activity to iterate this list and compare the modified date with the value stored in a variable
* If the value is greater than that of the variable, update the variable with that new value
* Use the variable in the Copy Activity’s Filter by Last Modified field to filter out all files that have already been copied
* After the files are copied in the destination folder, get the destination file metadata
* Use For Each activity to iterate through this list and get the last modified and file name
* If the Last Modified value is greater than value of variable stored earlier, perform a copy activity.
* Use the file name captured in earlier step to copy the file stored in the Destination folder to final Datawarehouse table

https://github.com/yogitasn/seattlepaidparking/blob/master/Documentation/DataFactoryDeltaLoadSteps.gif

[Incrementally Load New Files in Azure Data Factory by Looking Up Latest Modified Date in Destination Folder]( Incrementally Load New Files in Azure Data Factory by Looking Up Latest Modified Date in Destination Folder – business intelligist)

There were performance issues while copying the data from Destination to Azure SQL DW as Data Factory was not utilizing the full capability of Polybase to do the copy. The last 4 steps were added to leverage Polybase in the copy activity. This helped in reduction of pipeline execution from original 45 mins to approx 20 mins

