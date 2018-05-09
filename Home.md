# Welcome net-incident & NSG.WebSrv
This is a simple Network Incident (probes on website and routers) tracking and reporting system.
* Once the incidents are loaded...
  * Tracks incidents for separate devices.
  * Join multiple logs into an incident.
  * Automatically lookup by WhoIs and get NIC, IPS and abuse email address.
  * Track WhoIs, ping and correspondences in the notes,
  * Gernerate an initial incident report to the ISP and send it if mail service configured.
* Includes a sample powershell script for loading incident from a device.

## Development Installation of NSG.WebSrv ##

1. Always operate with least privileges (not as an administrator).  I am a developer, not an administrator.  Your team may have there own best practices that should be followed.

1. Download and install [NSG.Library](https://github.com/PHuhn/NSG.Library).  The [instructions](https://github.com/PHuhn/NSG.Library/wiki/NSG.Library)

1. Download **net-incident** master zip by the Clone or Download pull-down on the root folder of net-incident. I copied net-incident-master folder and pasted the folder to my development folder along side of the NSG.Library folder (you may have to delete and relink the **NSG.Library** projects, I did not have to).

1. I renamed net-incident-master to Net-Incident.

1. Download and install a WhoIs command line utility for the **server**.  I am using JWhoIs from [GNU-Win32](http://gnuwin32.sourceforge.net/packages/jwhois.htm).  I install my command in the C:\Bin\GnuWin32\bin folder.

1. From _Windows Explorer_ clicked NetIncidents.sln, and launch _Visual Studio 2017_. I use the Community edition.

1. Configure Web.Config.
   * In the _connectionStrings_ section, configure the _NetworkIncidentConnection_ item. You will most likely need to change the _Data Source_.
   * WhoIs command _Services:WhoisDir_ and _Services:WhoisCmd_
   * EMail service: the _Email:UseService_ can be _SendGrid_, _Mailgun_ or _Smtp_.  If _SMTP_ then configure the system.net mailSettings section of web.config.  If _SendGrid_ is the selected service then set the _Email:ApiKey_. If  _Mailgun_ is the selected service then set  the _Email:ApiKey_ and _Email:ApiKey_.
   * Set the _Production_ flag and the _LogLevel_.
1. Launch the _fake-smtp-server_ by the **fake-smtp** batch script in the **NSG.Library** folder.

1. Form _Visual Studio 2017_ go into the package manager command line and create the database by the following (make sure that NSG.WebSrv is selected): ` Add-Migration InitialCreate ` and ` Update-Database -verbose `

1. From _Visual Studio 2017_ go into the solution properties and set **NSG.WebSrv** as the startup project.

1. From _Visual Studio 2017_ go into **NSG.WebSrv** and **WebSrv_Tests** projects and set the build version desired (.Net Framework 4.6.1 default).

1. Launch the NSG.WebSrv project.

1. Create initial admin user: Click the Register link on the Home page and register yourself.  You will need to use _NSG Memb_ for the **Server Short Name**.

1. Convert initial admin user: Launch _SQL Server Management Studio_ and convert yourself to being a administrator.  Edit the top 200 of the _AspNetUserRoles_ table.  There should be only one row in the table the user just created.  Change the role from _pub_ to _adm_.

1. Create SQL security account: From the _SQL Server Management Studio_ expand the **Security** below **Databases**. Expand **Logins**.  If _NT AUTHORITY\LOCAL SERVICE_ or _NT AUTHORITY\NETWORK SERVICE_ accounts do not exist then add the desired account.  To add a login, right click the **Logins** and click _New Login..._ option.  From the _Login - New_ panel click the **Search...** button.  From the _Select User or Group_ panel click the **Advanced...** button.  From the _Select User or Group 2_ panel click the **Find Now...** button.  From the _Search results_ select either _LOCAL SERVICE_ or _NETWORK SERVICE_ desired account and click **OK** through the various panels to save this login account.

1. Set SQL security permissions: From the _SQL Server Management Studio_ expand the **Databases** and then expand **NetIncident2** database and finally expand **Security**.  To add a user, right click the **Users** and click _New User..._ option.  From the _Database User - New_ panel, click the _Login name_'s **...** button.  From the _Select Login_ panel, click the **Browse...** button.  From the _Browse for Objects_ panel, locate in the Matching Object in the selection and click the checkbox for the desired _NT AUTHORITY\LOCAL SERVICE_ or _NT AUTHORITY\NETWORK SERVICE_ account.  Click the **OK** button twice to return to the _Database User - New_ panel.  On the _Database User - New_ panel, copy and paste the _Login name_ and duplicate it in the _User name_ field, type **dbo** into the _Default schema_.  On the right side of the _Database User - New_ panel, click _Membership_.  From the _Database role membership_ check click db_datareader and db_datawriter and click the **OK** button.  The IIS website will run as this user, so the user needs to be granted permission to add, update and delete data.

1. Create development IIS web-site: Launch _Internet Information Services (IIS) Manager_ from the _Adminisitrative Tools_ control panel. Right click the **Sites** and click _Add Website..._ option.  Set **Site name** to _NI_Serivces_, **Physical path** to _C:\inetpub\NI_Services_, and **Port** to _9111_ (these values can be changed per situations).

1. Change IIS web-site App-Pool:  From the left panel of _Internet Information Services (IIS) Manager_ click the **Application Pool** select _NI_Serivces_ app-pool and then in the right panel click the _Advanced settings..._ link.  From _Advanced Settings_ panel click the _..._ in the **Identity** option.  From the _Application Pool Identity_ panel, change the **Built-in account** from _ApplicationPoolIdentity_ to either _LocalServices_ or _NetworkServices_ account.

1. Grant developer file permissions: In the _File Explorer_ grant yourself **Full Control** to _C:\inetpub\NI_Services_ website folder, so you can publish to the folder.

1. From _Visual Studio 2017_ go into **NSG.WebSrv** and _Publish_ the website to the _C:\inetpub\NI_Services_ website folder.

## Development Installation of the Angular CLI net-incident application ##
1. Download node modules: Launch a command line DOS prompt and navigate to the _Net-Incident\net-incident_ root Angular application folder.  At the command line enter `npm install` and wait for it to complete.  The _node_modules_ folder should contain over 30,000 files.  This folder should rarely be backed up.

1. Test the application: From the previous command line enter `ng test` and it should launch Chrome and continuously run all of the tests (to exit, enter Cntl C).

1. Download VS Code: I use VS Code to build the application (its free).  You can use what you desire.

1. Launch VS Code: Launch a command line DOS prompt and navigate to the _Net-Incident\net-incident_ root Angular application folder.  At the command line enter `code .`

1. Launch application web server: Launch a command line DOS prompt and navigate to the _Net-Incident\net-incident_ root Angular application folder.  At the command line enter `ng serve`  In a browser window, navigate to _localhost:4200_

## Testing of the Angular CLI net-incident application ##

1. In a browser window, navigate to _localhost:4200_ and login to the application.  You will need to use _NSG Memb_ for the **Server Short Name**.  If you do not enter the **Server Short Name** a separate panel will appear.

1. The _Network Incident grid_ will be empty.  Click the **+** icon to add an incident.

1. You will see an empty form, except for 4 fake log records.  Check the top one and the other three should now be filtered out and the WhoIs command should populate the _NIC_, _ISP_ and _abuse e-mail address_.  If the WhoIs command was successful but could not identity the abuse e-mail address, the WhoIs output will be stored in the Notes.

1. **Save** the incident and the application will return to the _Network Incident grid_.

1. Repeat the previous three steps two more times.

1. Edit the first network incident. 

   * Click the **+** to add a note.  From the _Type_ drop-down select **Ping**.  This can some time give you a deeper name of the network. After about 10 seconds the ping command should return.  Click the Save button on the note.

   * Click the **+** to add another note.  From the _Type_ drop-down select **ISP Rpt**.  This will take the template for the incident type and the data and create a JSON string containing an abuse email.  Click the Save button on the note.

1. Check the Mailed checkbox and click the **Save** button and the application will return to the _Network Incident grid_.

1. Repeat the previous edit step two more times.

1. In a browser window, navigate to _localhost:10080_ view the _fake-smtp-server_ to see that the three incident would have been mailled.
