# Maps Activity - Displays current location of user
__________________________________________________________________________________________________________________________
# Submitted by:
## Sirisha Rella
## Class-Id: 43
__________________________________________________________________________________________________________________________
# Objective:
The purpose of this assignment is to displays the user's current location in maps along with the latitude and longitude coordinates.
__________________________________________________________________________________________________________________________
# Code-snippets:

**Step-1:**
This is the API key of google maps.

![](https://github.com/SirishaRella/MeanStack/blob/master/ICP5/Documentation/Key.PNG)

**Step-2:**
OnMapReady function calls successfully once the map is loaded. 
* The **checkSelfPermission** checks whether the app has access to locationservice or not. 
* The **getLastKnownLocation** gets the current location of the user
* The **currentLocation.getLatitude()** and **currentLocation.getLongitude()** shows the current coordinates of the location.

![](https://github.com/SirishaRella/MeanStack/blob/master/ICP5/Documentation/OnMapready_JavaSnippet.PNG)
________________________________________________________________________________________________________________________
# GUI Snippets:
**Step-1:**
GUI that displays current location with coordinates.
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP5/Documentation/GUI_1.PNG)
![](https://github.com/SirishaRella/MeanStack/blob/master/ICP5/Documentation/GUI_2.PNG)
________________________________________________________________________________________________________________________
# Video - URL:
https://youtu.be/yXIGP2_jh8s
_________________________________________________________________________________________________________________________
# References:
* https://developer.android.com/training/location/retrieve-current