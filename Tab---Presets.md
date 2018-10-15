# Presets Tab
<br><br>
On the <i>Presets tab</i> you're able to build presets based on weight (significance), preconditions to be matched and actions to be executed. If you already created a preset, you'll find listing of them all.

<img src="https://i.imgur.com/qLX6s81.png" width="659" height="550" />

For existing presets you have the following choices:

* Devices (look up all known devices affected by this preset) 
* Edit (edit the existing preset)
* Destroy (delete the preset)

## Edit/Create Preset

<img src="https://i.imgur.com/4mrT0FI.png" width="853" height="514" />

### Channel
Channel name for this preset to execute under. If no name is give, the channel name defaults to "default." Channel names are used to group presets such that if an exception happen on one channel, only those presets on that channel are temporarily disabled.

### Weight
Presets with higher weight take precedents over those with a lower weight.

### Schedule
If specified, the preset will only be active during the time window specified.

The format is "<duration in seconds> <cron expression>". The cron expression specifies when the preset is active, and the duration is the time window in seconds.

Cron expression is in the format of: seconds minute hour day date.

For example, a schedule expression of /3600 * * 3 * 1-5/ would execute every morning from 3 AM to 4 AM for the months of Jan to May. Time specified is in UTC.

### Events
TR069 events that will trigger the preset. If no events are entered, then every time the CPE communicates with the ACS the preset will be evaluated.

### Precondition
Required precondition(s) for the preset to execute. Available options are taken directly from the /genieacs-gui/config/index_parameters.yml/ file. See [GenieACS GUI Config](https://github.com/genieacs/genieacs-gui/wiki/GenieACS-GUI-Config) for more information. All preconditions must be met for the preset to execute.

### Configurations
<img src="https://i.imgur.com/B9A3lIP.png" width="116" height="177" alt="Configuration options" />
Available options for setting parameter values, adding/removing tags, executing provision scripts, etc.
