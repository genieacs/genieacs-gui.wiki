<img src="https://raw.githubusercontent.com/Hezliman/Genie_Images/Hezliman/images/home%20tab%20online%20status.png" align="right" vspace="10" hspace="20" alt="Text?">
<b>Home Tab</b>
<br><br>
After logging into Genie-ACS GUI you're welcome on the home tab. This tab is used to show the online status of all known CPEs to GenieACS. The status is divided into 3 categories:

* Actually online (green)
* Recently online (yellow)
* Not seen for some time (red)

Today the values are "hard-coded" and can be viewed in <i>/pathtogenieacs-gui/config/graphs.json.erb</i>. Following time thresholds are implemented:

* Actually Online = Inform or other message within the last 10 minutes
* Recently Online = Inform or other message within the last 24 hours
* Probably Offline = No Inform or other message within the last 24 hours

<br>
<b>Future plans:</b>

In future GenieACS is going to read out the Periodic Inform Interval value from a preset (which you send to a CPE for basic configuration) and with that value the threshold is adjusted dynamically. If you set PI Interval to, let's say 2 hours (7200 as value), GenieACS intpretes this and counts this CPE as online, as long as another PI after that duration is received



 