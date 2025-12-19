This instance type is the core of this module. Each virtual device represents one device, as the user thinks about it.

As currently the only localization is German, this documentation will use the German names for various components.

# Usage
Each virtual device is split up into two parts. A front end, that defines what the device as capable of, and how a user should think about it, and the back end, that depends on the instances of the physical device(s). Not all combinations of front and back ends result in a functional virtual device, but all that make sense should. If you find one, that does not, please create an Issue, where you explain the problem in as much detail as possible.

## Values
Each virtual device has a string instance variable `WERT`, that can take various values, depending on the front end used. The following table shows which front ends allow which values for `WERT`. `WERT` can be modified by modifying the variable itself or by calling `VirtDev_WriteValue(int $InstanceID, string $Value)`.
|  | AN | AUS | STUFE:\<Number\> | WOCHENPLAN:\<id\> | AUSSCHALTVERZOEGERUNG:\<h\>:\<m\>:\<s\> | KONSTANTLICHT:\<Brightness\> | \<floatNumber\> | \<floatNumber\>:\<s\> | \<intNumber\> | FARBE:\<colorcode\> | AUF | AB | ZU | STOPP | TERMITE | SCHLITZE | DUNKEL | SONNENSCHUTZ | NACHTISOLIERUNG | PLAY:\<program\> | STATUS:\<program\> | AUSGEFAHREN | EINGEFAHREN | BEIBEWEGUNG | SENDERAUSWAHL | LAUTSTAERKE | LADEAUTOMATIK |
|---|---|---|---|----|----|----|----|----|----|----|---|----|----|----|----|---|----|----|----|----|-----|-----|-----|-----|-----|------|-----|
| Description | Turn on | Turn off | Set to the level provided | Set according to a Schedule event. The event should set a string variable to any of the valid values for a virtual device. The \<id\> should be the id of the string variable | Turn the device on and after the specified time has elapsed back off | Ensure the room has the intended level of brightness in lumen | can be in the range [0,1] or (1,100] with the later being interpreted as percentages | same as \<floatNumber\> but switch over the span of s seconds | depends on device | Set the light to this color | open | down | close | stop wherever in the current state of the device and set it to it's value to a \<floatnum\> so that the hardware does not change | Use the Termite master instance to determine the open state | same as 0.75 | Ensure the room is dark | Prevent the room from receiving too much sunlight | Reduce heat loss during the night | Play the selected program | Display the selected status program | Moved out | retracted | turn on if a person is detected nearby | Choose a channel | set the volume | charge when empty |
| Dummy |
| Kochplatte | yes | yes | | yes |
|Backofen |  yes | yes | | yes |
| Fensterkipper | |||yes||| yes |||| yes||yes||yes|
| Akku |  yes | yes | | yes |||||||||||||||||||||||planned |
| Dunstabzugshaube ||yes|planned|
| Lüftung ||yes|planned|yes|
| Dimmbares Licht |yes | yes || yes|yes|planned | yes | yes | |||||yes||||||||||yes|
| Schaltbares Licht |yes | yes || yes|yes|planned ||| |||||||||||||||yes|
| RGB-Licht |yes | yes || yes|yes|planned | yes | yes | |planned||||yes||||||planned|planned|||yes|
| Heizung |yes|yes| | yes|||||yes (target temperature)|
| Steckdose |yes|yes||yes|yes|
| Rolladen ||||yes||planned|yes||||yes|yes|yes|yes||yes|planned|yes|yes|
| PC |yes|yes|
| Torantrieb |||||||||||yes||yes|planned|
| Markiese ||||yes|||yes|||||||yes||||yes||||yes|yes
| Volant ||||yes|||yes||||yes|yes||yes||||yes|
| Wäscheständer |||||||yes||||yes|yes||yes|
| Nebler |yes|yes||yes||||| planned (target humidity)|

In addition to `WERT` virtual devices can have other instance variables, depending on the chosen front end. This table shows which front ends result in which additional instance variables.
| Frontend | Aditional instance variable | 
|----|----|
| Dummy | None |
| Kochplatte | boolean: on (true) or off (false) |
|Backofen | boolean: on (true) or off (false) |
| Fensterkipper | float: closed (0.0) to open (1.0) |
| Akku | boolean: charging on (true) or off (false) |
| Dunstabzugshaube | integer: set the level |
| Lüftung | integer: set the level |
| Dimmbares Licht | boolean: on (true) or off (false) <br> float: off (0.0) to on (1.0) |
| Schaltbares Licht | boolean: on (true) or off (false) |
| RGB-Licht | boolean: on (true) or off (false) <br> float: off (0.0) to on (1.0) |
| Heizung | integer: set the target temperature |
| Steckdose | boolean: on (true) or off (false) |
| Rolladen | float: closed (0.0) to open (1.0) |
| PC | boolean: on (true) or off (false) |
| Torantrieb |boolean: open (true) or closed (false) |
| Markiese | float: moved in (0.0) to moved out (1.0) |
| Volant | float: moved in (0.0) to moved out (1.0) |
| Wäscheständer | float: retracted (0.0) to extended (1.0) |
| Nebler | integer: set the level |

# Configuration
As further configuration options depend on the choice of front and back end, please apply all changes frequently and check for new configuration options after every apply.

## Front end
To configure a virtual device, first choose the front end from the drop-down. Then apply the changes. Depending on the chosen front end new configuration options will appear. 
The following table shows these additional settings depending on the front end. 
| | Nutze VirtualDeviceSettings | Termite Master | Bewegungsmelder | Temperatur-Sensor-Wert draußen | Ort | Uhrzeit für frühesten Sonnenschutz | Uhrzeit für spätesten Sonnenschutz |
|----|----|----|----|----|----|----|----|
| Description | Use (and don't show) settings, that can be set in the Virtual Device Settings instance | Termite Master instance that determines if the window should ventialte | The presence detector used to turn the light on depending on the presence of a person | A variable the has the current temperature outside as its value | Used to get the local weather forecast | Don't activate the `SONNENSCHUTZ` before this time | Don't activate the `SONNENSCHUTZ` after this time | |
| Dummy |
| Kochplatte |
|Backofen | 
| Fensterkipper | used | yes |
| Akku |
| Dunstabzugshaube |
| Lüftung |
| Dimmbares Licht ||| yes |
| Schaltbares Licht ||| yes |
| RGB-Licht ||| yes |
| Heizung |
| Steckdose |
| Rolladen | used | yes || yes | yes | yes | yes |
| PC |
| Torantrieb |
| Markiese | used | yes || yes | yes | yes | yes |
| Volant | used | yes || yes | yes | yes | yes |
| Wäscheständer |
| Nebler |

## Back end
Currently there is no list of officially supported devices and which back end to use for them. Always try the most specific back end first; if you experience problems try a more generic one. If no back end achieves satisfactory results for your device feel free to create a pull request to add one.