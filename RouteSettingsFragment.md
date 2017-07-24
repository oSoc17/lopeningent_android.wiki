# RouteSettingsFragment

The RouteSettings is a fragment that is a part of IntroActivity.
The RouteSettings contains the functionality to get and store user preferences, these preferences will be used to generate routes. The preferences are saved and will stay the same after restarting the app.

The `setButtons()` method provides functionality to the add and substract buttons for the distance or time value.
The buttons are set with an `RepeatUpdateHandler` that either increments or decrements the value every 50 miliseconds the button is pressed. The type of value that is incremented or decremented depends on the checked button "Distance" (km) or "Time" (HH:MM).

The POI checkbuttons is a listview created with the adapter `SettingsAdapter`(found under CustomSettings folder).
There are local variables for `SharedPreferences` and `SharedPreferences.Editor` to store and receive preferences (this is also used in the adapter). The string values for the list is received through the `GuiController`.





