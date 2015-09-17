Requires at least Visual Studio 2013.

###1. Create a .NET-backed Azure Mobile App Service (formerly Azure Mobile Service)

This task is beyond the scope of this instruction document. You may find more information here:
http://azure.microsoft.com/en-us/updates/general-availability-mobile-services-net-backend/

The basic overview is:

1. Create a .NET-backed service instance via Azure's web portal.
2. Connect to your Azure account from Visual Studio, and select the Azure Mobile App Service that you just created via the web interface.
3. Publish the Azure Mobile App Service to your selected Azure service instance via Visual Studio.

Find more information in Microsoft's documentation about Azure Mobile App Services.

###2. Publish the service

In the solution named XamarinCRMv2CatalogDataService, there is an identically named XamarinCRMv2CatalogDataService project. Right-click and select "Publish". This will prompt you to login to your Azure account, and will then present a wizard-type dialog that will allow you to publish the .NET-backed service to Azure.

[[images/XamarinCRMv2CatalogDataService_publish.png]]