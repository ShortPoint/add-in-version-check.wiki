# Step 1

Open PowerShell console as Administrator, just as shown below:

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/1067664628/original/aeZyJ5LhDK5QSAkrk0phE9dfi4g52ZZi0g.gif?1532502533)

# Step 2

Navigate to the folder where you have cloned the repository:

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/1067664755/original/Yw4j1TdMa4s-_JMYkEex3Tnkw_FdFgXS1g.gif?1532502721)

# Step 3

Execute the script by following command:

`./VersionExtractorShortPoint.ps1 -SharePointAdminUrl "https://<TenancyName>-admin.sharepoint.com" -SharePointAdminUser "<Global Admin Username>" -SharePointAdminPassword "<Global Admin Password>" -CSVExportFilePath "<Full Path Name of the  CSV file where you want to get the report>" -sharePointAssembliesPath "<Path where the SharePoint Client Assemblies are located>"`

![](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/1067665119/original/5ZYjjgKF3g7aAJhc59Vha6yoFC1SKLMs1A.gif?1532503386)

Here is a description of all the parameters:

**SharePointAdminUrl**: Specify the URL of your SharePoint Online Admin center. URL should be in the following format https://<tenancyName>-admin.sharepoint.com
**SharePointAdminUser**: Specify the SharePoint Online Administrator user name. Ex. admin@shortpoint.onmicrosoft.com
**SharePointAdminPassword**: Specify the SharePoint Online Administrator password.
**CSVExportFilePath**: Specify the path with filename where you want the Script to output the results. E.g.: c:\ShortPoint\versions.csv
_Note: The file should not already exist. If it does, this script will overwrite it._
**sharePointAssembliesPath**: We required following assemblies to make the script work:
1.         Microsoft.SharePoint.Client.Runtime.dll
1.         Microsoft.SharePoint.Client.dll
1.         Microsoft.Online.SharePoint.Client.Tenant.dll

You can either download SharePoint Online client assemblies from MSDN OR you can use the one provided with the script .zip in assemblies folder, here in this parameter you will have to specify path of the folder which contains above three assemblies.

_Note: Sometimes while downloading the DLLs, operating system blocks the DLL files. You need to unblock the files before executing the PowerShell from file properties of each DLL one by one._

Once above script is executed successfully, you can now see the CSV file generated. It will look something like this:

![](https://content.screencast.com/users/AshaKhubani/folders/Jing/media/2303007d-6805-4baf-a11d-3d6317433939/2018-07-25_1305.png)


***
Thank you for your attention!
