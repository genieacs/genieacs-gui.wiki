# Presets Tab
<br><br>
On the <i>Presets tab</i> you're able to build presets based on weight (significance), preconditions to be matched and actions to be executed. If you already created a preset, you'll find listing of them all.

<img src="https://imgur.com/a/iGbqNYc" />

For existing presets you have the following choices:

* Devices (look up all known devices affected by this preset) 
* Edit (edit the existing preset)
* Destroy (delete the preset)

## Edit/Create Preset

<img src="https://imgur.com/a/6Lau6uV" />

### Channel
Channel name for this preset to execute under. If no name is give, the channel name defaults to "default." Channel names are used to group presets such that if an exception happen on one channel, only those presets on that channel are temporarily disabled.

### Weight
Presets with higher weight take precedents over those with a lower weight.

### Schedule
If specified, the preset will only be active during the time window specified.

The format is "<duration in seconds> <cron expression>". The cron expression specifies when the preset is active, and the duration is the time window in seconds.

Cron expression is in the format of: seconds minute hour day date.

For example, a schedule expression of /3600 * * 3 * 1-5/ would execute every morning from 3 AM to 4 AM for the months of Jan to May. Time specified is in UTC.

