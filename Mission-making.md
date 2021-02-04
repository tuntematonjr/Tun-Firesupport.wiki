![editor](https://i.gyazo.com/377143f8eb3e079ed23e1b26e138c29a.jpg)
1. There is 2 modules. Gun and Ammo.
2. Gun module. Each gun module represent one "battery".
3. Ammo module. You can have multiple ammo modules for one gun module.



![Gun Module](https://i.gyazo.com/9ae1386714bb6e3d930eb090f44bb133.jpg)
* Gun classname: give vehicle classname in non string format. ie.`B_Mortar_01_F`
* Displayname: Unique name wich is shown in arty list
* Countdown: Delay until rounds are fired (calculation delay. Seconds). This is minium delay and is always added to ETA with time of flight.
* Min Delay: Min delay between shots (Seconds)
* Min Spread: Min spread for rounds what user can give. default:100m
* Side: Which sides gun is this: west, east, resistance, civilian
* Min Range: Minium range where this artillery unit can shoot
* Max Range: Max Range where this artillery can shoot.
* Create marker: Create marker to map, where this "unit" is located.



![Ammo module](https://i.gyazo.com/fdb7f2755404bf10e2ae08df7deb065c.jpg)
Ammo: Put ammo magazine classname. ie.`8Rnd_82mm_Mo_shells`
Count: Ammo count.