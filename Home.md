# Welcome Net-Incident & NSG.WebSrv
This is a simple Network Incident (probes on website and routers) tracking and reporting system.
* Once the incidents are loaded...
  * Tracks incidents for separate devices.
  * Join multiple logs into an incident.
  * Automatically lookup by WhoIs and get NIC, IPS and abuse email address.
  * Track WhoIs, ping and correspondences in the notes,
  * Gernerate an initial incident report to the ISP and send it if mail service configured.
* Includes a sample powershell script for loading incident from a device.

## Installation ##
1. Always operate with least privileges (not as an administrator).
1. Download and install [NSG.Library](https://github.com/PHuhn/NSG.Library).  The [instructions](https://github.com/PHuhn/NSG.Library/wiki/NSG.Library)
1. Download download the master zip by the Clone or Download pull-down on the root folder of net-incident. I copied net-incident-master folder and pasted the folder to my development folder along side of the NSG.Library folder.
1. I renamed net-incident-master to Net-Incident.
1. From _Windows Explorer_ clicked NetIncidents.sln, and launch _Visual Studio 2017_. I use the Community edition.
1. Configure Web.Config.
1. From _Visual Studio 2017_ go into NSG.WebSrv and WebSrv_Tests projects and set the build version desired (.Net Framework 4.6.1 default).

