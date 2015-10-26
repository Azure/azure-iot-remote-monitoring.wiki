[Currently applies only to October-Integration]

Cloud deployment creates the following cloud resources:
* 1 x IotHub - S2
* 1 x DocumentDB - Standard
* 1 x Storage - Standard GRS
* 1 x Servicebus namespace - basic
* 2 x Eventhub
* 3 x Stream Analytics jobs - standard
* 4 x Website - standard
* 1 x Bing Maps api

To create these resources, you run "build.cmd cloud [debug | release] <serviceName>" from the repo root directory.  

This command will:
* save account name, subscription, and deployment location into the <serviceName>.config.user file
* create an Active Directory application in your directory and assign you as role administrator
* provision the resources and connect the Stream Analytics jobs to the IotHub, EventHub, and Storage account
* build and upload the current repo code as a zip package to the storage account
* deploy 2 instances of the website and 2 instances of the webjobs
