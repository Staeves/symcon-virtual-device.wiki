The Termite Master is a special virtual device with no real world counterpart. There can be multiple instances, but usually one is sufficient.

# Idea
Opening windows for ventilation is most efficient when done in multiple rooms simultaneously. In order to achieve this, the Termite Master instance decides when it is a good time to open the windows based on the inside and outside temperatures. Each window then simply adheres to the Termite Master when switched to `TERMITE`. For some values a blind might also open slightly when the Termite Master calls for ventilation to not block the airflow. 

# Instance variables
The Termite Master has 3 instance variables. The inside minimum and maximum temperature can be modified. The termite master then tries to keep the inside temperature within that range. The `Open` variable is true if the windows should be opened and false otherwise. 