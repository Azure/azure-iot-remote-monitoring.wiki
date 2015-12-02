This document has been moved with our other [Azure.com Documentation](https://azure.microsoft.com/en-us/solutions/iot-suite/#documentation). You can find the latest version [here](https://azure.microsoft.com/en-us/documentation/articles/iot-suite-permissions/).

> ### Azureiotsuite.com
> When you first log-in to [azureiotsuite.com](https://www.azureiotsuite.com), we go through a few stages to see what permission levels you have given the selected Azure Active Directory (AAD) tenant and Azure subscriptions. 

> 1. The site first finds out from Azure which AAD tenants you belong to in order to populate the list of tenants seen next to your logged in username. At this time, we can only obtain user tokens for one tenant at a given time. As a result, when you switch to a different tenant using the dropdown, we re-log you in to that tenant and obtain the tokens for the given tenant. 
> 	
> 2. Then the site finds out from Azure which subscriptions you have associated with the selected tenant. You can see the available subscriptions when you're creating a new preconfigured solution.
> 	
> 3. Finally, the site gets all resources in the subscriptions and resource groups tagged as preconfigured solutions populate the home page as tiles.  
> 	

> ### AAD roles
> More information on administrator roles in AAD can be found [here] (https://azure.microsoft.com/en-us/documentation/articles/active-directory-assign-admin-roles/), but for our purposes we focus mainly on the Global Administrator and the Domain User/Member. 

> **Global Administrator**
> There can be many global administrators per AAD tenant. When you create an AAD tenant, you are by default the global administrator of that tenant. The global administrator can provision a preconfigured solution and is assigned an ADMINISTRATOR role for the application inside of their AAD tenant. However, if another user in the same AAD tenant creates an application, the default role the global administrator is granted is IMPLICIT READ ONLY. Global administrators can assign roles for applications using the [Azure Management portal] (https://manage.windowsazure.com/)

> **Domain User/Member**
> There can be many domain users/members per AAD tenant. A domain user can provision a preconfigured solution through [Azureiotsuite.com](https://www.azureiotsuite.com). The default role they are granted then is ADMINISTRATOR for the application they've provisioned. They can create an application with build.cmd in this repository, but the default role they are granted is IMPLICIT READONLY, as they do not have permission to assign roles. If another user in the AAD tenant creates an application, they are assigned the IMPLICIT READONLY role by default for that application. They do not have the ability to assign roles for applications; therefore cannot add users or roles for users for an application even if they've provisioned it. 

> **Guest User/Guest**
> There can be many guest users/guests per AAD tenant. Guest users have a limited set of rights in the AAD tenant. As a result, Guest users cannot provision a preconfigured solution in the AAD tenant. 

> **Create or Edit users in Azure AD**
> Instructions on how to create or edit users in Azure AD can be found [here](https://azure.microsoft.com/en-us/documentation/articles/active-directory-create-users/).

> **Assign App roles in AAD** Instructions for how to assign app roles can be found [here](https://github.com/Azure/azure-iot-remote-monitoring/wiki/Manually-setting-up-roles-and-assigning-permissions-in-Azure-Active-Directory-(AAD)#assigning-users-to-the-roles)

> ### Subscription roles 
> A detailed breakdown of Account Administrator, Service Administrator, and Co-Admins can be found [here] (https://msdn.microsoft.com/en-us/library/azure/hh531793.aspx), but for our purposes we focus mainly on the Service Administrator and the co-administrator.

> **Service Administrator**
> There can only be one service administrator per Azure subscription. The service administrator is authorized to access the Azure Management Portal for all subscriptions in the Azure account. They have the ability to add co-administrators on the subscription. They also are the only user that has permissions to create a mapping between subscription and AAD tenant. 
> 	
> **Co-Administrator**
> There can be many co-administrators per Azure subscription. Same permissions as a service administrator, but cannot change the association of subscriptions to Azure Active Directories. 

> **Add a co-administrator to an Azure subscription**
> Instructions for how to add a co-administrator can be found [here](https://msdn.microsoft.com/en-us/library/azure/gg456328.aspx)

> #### Application roles
> There are two defined and one implicit role we have defined in the application we've created for you when you provision a preconfigured solution. 
> - ADMINISTRATOR - Has full control to add, manage, and remove devices
> - READ ONLY - Has ability to view devices
> - IMPLICIT READ ONLY - This is the same as Read Only, but is granted to all users of your AAD tenant.
> This was done for convenience during development. You can remove this role by modifying the [RolePermissions.cs](https://github.com/Azure/azure-iot-remote-monitoring/blob/master/DeviceAdministration/Web/Security/RolePermissions.cs) 

> **Changing Application Roles**
> You must be an AAD global administrator to change roles for a user: 

> 1) Go to the [Azure Management portal](https://manage.windowsazure.com/)

> 2) Select Active Directory

> 3) Click the name of your AAD tenant 

> 4) Click Applications. 

> 5) If you don't see your application in the list, switch the "Show" drop down to "Applications my company owns" and click the check mark. 

> 6) Click the name of the application that matches your preconfigured solution name. 

> 7) Click users. 

> 8) Select the user you want to switch roles. 

> 9) Click the assign button and role you'd like to assign, click the check mark. 
> 	
> ### FAQ

> **I'm a service administrator and I'd like to change the directory mapping between my subscription and a specific AAD tenant. How do I do this?**

> 1) Go to the [Azure Management portal](https://manage.windowsazure.com/), click Settings in the list of services on the left-hand side.

> 2) Select the subscription you'd like to change the directory mapping to.

> 3) Click Edit Directory.

> 4) Select the Directory you would like to use in the dropdown. Click the forward arrow.

> 5) Confirm the directory mapping and affected co-administrators. Note: if moving from another directory, all co-administrators from the original directory will be removed.

> **I'm a domain user/member on the AAD tenant and I've created a preconfigured solution. How do I get assigned a role for my application?**

> Ask a global administrator to assign you as a global administrator on the AAD tenant to get permissions to assign roles to users yourself or ask a global administrator to assign you a role. If you'd like to change the AAD tenant your preconfigured solution has been deployed to, see the next question. 

> **How do I switch the AAD tenant my remote monitoring preconfigured solution and application are assigned to?**

> You can run a cloud deployment from https://github.com/Azure/azure-iot-remote-monitoring and redeploy with a newly created AAD tenant. Since you are by default a global administrator when you create a new AAD tenant, you will have access for adding users and assigning roles to those users. 

> 1) Create a new AAD directory in the [Azure Management portal] (https://manage.windowsazure.com/). 

> 2) Go to [https://github.com/Azure/azure-iot-remote-monitoring](https://github.com/Azure/azure-iot-remote-monitoring) (see more information on Cloud deployments [here](https://github.com/Azure/azure-iot-remote-monitoring/wiki/Cloud-deployment)) 

> 3) Run build.cmd cloud [debug | release] < same name as previously deployed remote monitoring solution > (i.e. build.cmd cloud debug myRMSolution)

> 4) When prompted, set the tenantid to be your newly created tenant instead of your previous tenant.  

> **Why am I seeing this error?** _Your account does not have the proper permissions to create a solution.  Please check with your account administrator or try with a different account._

> You may be a guest/guest user in the specified tenant. Please try switching tenants. 

> **Why am I seeing this error when I have an Azure subscription?** _An Azure subscription is required to create pre-configured solutions. You can create a free trial account in just a couple of minutes._

> If you're certain you have an Azure subscription, validate the tenant mapping for your subscription and ensure the correct tenant is selected in the dropdown. 
