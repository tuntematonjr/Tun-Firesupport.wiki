# Usage
![Main screen](https://i.gyazo.com/161286df15d18d9adbd56ff09cc3ed9b.jpg)
This is the main screen when you first open it from ACE SelfInteraction.

Every player who has "Military Tablet" classname:`tun_tablet` item, can call firesupport.

##  Main screen
![All the things](https://i.gyazo.com/720a822ca2d6275c23949759e28217d1.jpg)
1. Choose gun and ammo type. Number inside () is gun count.
2. Coordinates or TRP
    > Only numbers. Easting is x (horizontal) axis (read from top or bottom side of map) and Northing is y (vertical) axis (read from left or right side of map). Max 5 digit accuracy.

    >  If using TRP, choose it from drop down menu.

3. Toggle to use TRP.
4. Toggle to use timed barrages
5. Give in game clokc time in HH:MM:SS when barrage should start.
6. Only Numbers. How many rounds will be shot.
7. Only numbers. Spread for fire mission (meters).
8. Only numbers. Delay between splashes.
9. Firemode
    >  Standard = Well standard firemission. You give one point where to shoot and rounds come around it.

    >  Creeping Barrage = You give a start and end point. Shells will slowly move from point A to point B.

    >  The Wall = You give start and end point. But shells will be fired randomly between these two points.
10. Toggle volley fire. If enabled, all guns will fire same time. If not, guns will keep constant barrage one shell at time.
11. Remaining ammo for currently selected ammotype.
12. Estimated time to splash.
13. Change view mode to bookmarks etc.
14. Gun status. Avaible, firing etc.
15. Fire or add queue.

##  Bookmarks
![Bookmark](https://i.gyazo.com/cfffc3a5390e304d6cac4fd87975d341.jpg)
1. To export, copy and save this array somewhere, like desktop text file.    To import bookmarks, copy your array of values here.
    > example array: `[[["Wall firemission 1 [TRP-Norht Factory [031:070]]","031","068","00000","00000",[0,0],"Mortart 1 (1)","HE Mortar Shells",2,"The Wall","50","50","2",true,true,false,"HH","MM","SS",true,0,1,"TRP-Norht Factory [031:070]","TRP-South houses [02900:06699]"]],[["TRP-Norht Factory [031:070]","031","070"],["TRP-South houses [02900:06699]","02900","06699"],["TRP-Church [031:068]","031","068"]]]`
2. Create TRP from current first coordinate set.
3. Copy paste array of values to edit box at left (1.) and press this.
4. After pressing this button. Copy paste array from edit box at left (1.) to somewhere else, like a text file at your desktop and save it.
5. Give name for firemission/TRP for bookmark. All TRPs will get "TRP-" prefix
6. Save bookmark from currently set settings (gun, ammo, coordinates etc.)
7. Remove currently selected bookmark/trp.
8. Bookmark and TRP list. To use bookmarks just select them.
