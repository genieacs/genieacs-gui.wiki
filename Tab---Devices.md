<b>Devices Tab</b>
<br><br>
The devices tab consists of two parts, filters and the list view, and gives you an overview over all CPEs (that were connected to GenieACS once) Thos occurs regardless of their current <i>online state</i>. As more CPEs connect to the ACS, the longer and confusing that list gets. It is advised to apply one or more filter.

**Filter:**

<img src="https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/devices%20tab%20filter.png" align="right" vspace="10" hspace="20" alt="Text?">
With these filters, as previously mentioned you can combine them with another, you can narrow down your selection to present you only those CPEs you want to see. There is a transition from <i>home tab</i> to <i>devices tab</i> with preset filter (lastInform). So if you choose all <i>online</i> CPEs on home, only those who match that creteria will be presented on the devicees tabs. If you want to see all entries change to <i>Devices</i> directly via GUI.  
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

**Device view:**

The "view" page for a given CPE is divided into 3 segments:

* Summary header
* Task queue
* Device paramters
