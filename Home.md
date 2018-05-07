# Welcome Net-Incident & NSG.WebSrv
This is a simple Network Incident (probes on website and routers) tracking and reporting system.
* Once the incidents are loaded...
  * Tracks incidents for separate devices.
  * Join multiple logs into an incident.
  * Automatically lookup by WhoIs and get NIC, IPS and abuse email address.
  * Track WhoIs, ping and correspondences in the notes,
  * Gernerate an initial incident report to the ISP and send it if mail service configured.
* Includes a sample powershell script for loading incident from a device.

## Development Installation ##
1. Always operate with least privileges (not as an administrator).
1. Download and install [NSG.Library](https://github.com/PHuhn/NSG.Library).  The [instructions](https://github.com/PHuhn/NSG.Library/wiki/NSG.Library)
1. Download **net-incident** master zip by the Clone or Download pull-down on the root folder of net-incident. I copied net-incident-master folder and pasted the folder to my development folder along side of the NSG.Library folder (you may have to delete and relink the **NSG.Library** projects, I did not have to).
1. I renamed net-incident-master to Net-Incident.
1. Download and install a WhoIs command line utility for the **server**.  I am using JWhoIs from [GNU-Win32](http://gnuwin32.sourceforge.net/packages/jwhois.htm).  I install my command in the C:\Bin\Whois folders.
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
1. Click the Register link on the Home page and register yourself.  You will need to use _NSG Memb_ for the **Server Short Name**.
1. Launch _SQL Server Management Studio_ and convert yourself to being a administrator.  Edit the to 200 of the AspNetUserRoles table.  There should be only one row in the table the user just created.  Change the role from _pub_ to _adm_.

