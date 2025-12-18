This instance type is the core of this module. Each virtual device represents one device, as the user thinks about it.

As currently the only localization is German, this documentation will use the German names for various components.

# Configuration
The Configuration of a virtual device is split up into two parts. A front end, that defines what the device as capable of, and how a user should think about it, and the back end, that depends on the instances of the physical device(s). Not all combinations of front and back ends result in a functional virtual device, but all that make sense should. If you find one, that does not, please create an Issue, where you explain the problem in as much detail as possible.

As further configuration options depend on the choice of front and back end, please apply all changes frequently and check for new configuration options after every apply.

## Front end
The front end determines the values the virtual device can be switched to and which instance variables it provides (in addition to `WERT`).

The following table shows which front end features which additional instance variables and their effect.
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


The following table shows the additional settings, that depend on the front end. 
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
