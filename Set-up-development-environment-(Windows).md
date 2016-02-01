The prerequisites for setting up the remote monitoring preconfigured solution are: 
- Azure SDK 2.7.1 (You can download this version from [Azure SDK for .NET][azuresdkdownload]) 
- Visual Studio 2013 Update 4
- [Azure Powershell 0.9.8.1](https://github.com/Azure/azure-powershell/releases/tag/v0.9.8-September2015) (see [How to install and configure Azure PowerShell][powershell])

**Note:** You should verify that the NuGet Package Manager is configured correctly in Visual Studio before you continue:
 1. Launch Visual Studio 2013.
 2. Click **Tools**, and then click **Options**. In the **Options** dialog, click **NuGet Package Manager** and then click **Package Sources**.
 3. Make sure that **nuget.org** is selected in the list of available package sources, and then click **OK**.


[azuresdkdownload]: http://azure.microsoft.com/en-us/downloads/archive-net-downloads/
[powershell]: http://azure.microsoft.com/en-us/documentation/articles/powershell-install-configure/