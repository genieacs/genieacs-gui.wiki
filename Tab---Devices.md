<b>Devices Tab</b>
<br><br>
The devices tab consists of two parts, filters and the list view, and gives you an overview over all CPEs (that were connected to GenieACS once) Thos occurs regardless of their current <i>online state</i>. As more CPEs connect to the ACS, the longer and confusing that list gets. It is advised to apply one or more filter.
<br>
<br>
<br>
**Filter:**

<img src="https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/devices%20tab%20filter.png" align="right" vspace="10" hspace="20" alt="Text?">
With these filters, as previously mentioned you can combine them with another, you can narrow down your selection to present you only those CPEs you want to see. There is a transition from <i>home tab</i> to <i>devices tab</i> with preset filter (lastInform). So if you choose all <i>online</i> CPEs on home, only those who match that creteria will be presented on the devicees tabs. If you want to see all entries change to <i>Devices</i> directly via GUI.  
<br>
<br>
<br>
<br>
<br>
**List view:**

If you selected the list view (no filter) a table is presented for all known entries. Those entries are presented with some data (which are known and stored in GenieACS database, if unknown you see <i>blank</i>):

* Serial Number of the device
* Product class of the device
* Software version of the device
* MAC address of the Interface (over which the connection to GenieACS was established)
* IP address of current PPPoE Session (over which the connection to GenieACS was established)
* WLAN SSID of the device
* Last inform

![List view of devices](https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/devices%20tab%20list.png)

On the lower end there is link <i>Download</i> with which you can download the whole (displayed, depending on filters) list as .csv file.

Not seen in the image, but when you move your mouse pointer right to the <i>Last inform</i> value a <i>show</i> link will be displayed. Via that link you can open all information for the chosen CPE which are known and stored in the database.
<br>
<br>
<br>
**Device view:**

The "view" page for a given CPE is divided into 3 segments:

* Summary header
* Task queue
* Device parameters
<br>
<br/>

<u>Summary header:</u>

The summary segment displays some general data of the CPE. Definition of what parameters are to be displayed can be found in <i>/pathtogenieacs-gui/config/summary_parameters.yml</i>. If you want to changed those, you have to change the "backend" (GenieACS) too. For that, see _**<insert link for summary modification later>**_

The default summary looks like this:

![Summary header in CPE view](https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/devices%20tab%20cpe%20view%201.png)

<b>Hint!:</b> Above the summary header is the <i>tag</i> function. With this you can assign a tag value (be it unique or as group tag) for the purpose to allow grouping of devices for search and preset conditions (tag is a preset condition, see [Presets tab](https://github.com/zaidka/genieacs-gui/wiki/Tab---Presets)). It's not TR-069 functionality, just a mechanism implemented in GenieACS.
<br>
<br>

<u>Task queue:</u>

The next segment is the task queue. If CPE isn't recognized online anymore, GenieACS stores a task and the status can be seen here. Apparently there is no running task at the moment

![Task queue](https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/devices%20tab%20cpe%20view%202.png)
<br>
<br>
<u>Device parameters:</u>

The last segment is device parameters, main object on devices view. Here you can find all parameters (according to the specifications (e.g. TR-069, TR-098 etc.) & proprietary ones) who were sent from CPE to ACS and stored in the database. 

Above the parameters table you find a search bar. If you look for a certain parameter and you know it's name, simply enter it here and if it's in the list, it will be displayed solely.

It is not shown in screenshot, but when you hover over an entry, options like <i>edit</i> (to change the value) or <i>refresh</i> (to retrieve the latest value) are displayed. What option is displayed depends on the implemented service model within the TR069 client of the CPE. The same applies to proprietary Nodes.

![Device parameters entry list](https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/devices%20tab%20cpe%20view%203.png)

Below the parameters table you furher find 3 option

* Reboot - reboots the CPE
* Factory reset - resets the CPE to it's factory defaults
* Push File - sends file to the CPE

The Push File link is mainly used for upgrading device's firmware. The reason this was not called simply "Upgrade" is because it's not strictly just for firmware upgrade. You could push configuration files, web content (for device's admin portal), or other kind of files depending on the device. But the main use is firmware upgrade.