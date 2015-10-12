Local deployment creates the following cloud resources used by the solutions running locally:
* IotHub - S1
* DocumentDB - Standard
* Storage - Standard GRS
* Servicebus namespace/Eventhub
* 3 Stream Analytics jobs

To create these resources, you run "build.cmd local" from the repo root directory.  

This command will:
* save account name, subscription, and deployment location into the local.config.user file
* create an Active Directory application in your directory and assign you as role administrator
* provision the resources and connect the Stream Analytics jobs to the IotHub, EventHub, and Storage account

In addition it will save connection strings, end points, etc. in the local.config.user file, which git is setup to ignore (*.user files).  When you start either the web site or the webjob project, the configuration these services need will be retrieved from this file as well.