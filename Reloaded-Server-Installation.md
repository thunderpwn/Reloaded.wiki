Reloaded Server Installation
-------------------------

Reloaded is built on ETpub but is no longer just a serverside installation.

You know need the clients in your reloaded folder that should be located in your wolfenstein enemy-territory beside etmain and other mods folders.



Important
---------

We highly recommended that you are using the latest
Wolfenstein - Enemy Territory release, currently version 2.60b,
to set up or running a public reloaded dedicated server!


Linux
-----

1) Create a directory named 'reloaded' next to the 'etmain' directory in either
the Enemy Territory installation directory or the ~/.etwolf/ directory of
the user that runs etded.x86. By default the game installation directory
is located at /usr/local/games/enemy-territory/.

2) Copy the linux/qagame.mp.i386.so file from the reloaded distribution to
the 'reloaded' directory created in step one.

3) If you have decided to use the reloaded distribution with Lua API support
you will need the liblua5.1.so file located in the Enemy Territory
installation directory where etded.x86 or et.x86 is located.

Important: Currently reloaded's qagame supports Lua 5.1.4.

3.1) Download the LuaBinaries for Linux from
http://luabinaries.luaforge.net/download.html (in most cases
lua5_1_4_Linux26g4_lib.tar.gz). Or use the files provided in release package.

3.2) Unzip the downloaded archive and copy the liblua5.1.so file to your
Enemy Territory installation directory, beside etded.x86 or et.x86.

3.3) Make sure to have the correct permissions set to liblua5.1.so
(chmod a=r,u+w liblua5.1.so).

Hint: If you haven't access to the Enemy Territory installation
directory, e.g. a rented server, you have to ask your admin
to copy the necessary files for you.

4) To use the country flags feature, you will need the GeoIP.dat database file
located in the 'reloaded' directory from step one.

4.1) Download the compressed GeoIP database file GeoIP.dat.gz from
http://geolite.maxmind.com/download/geoip/database/GeoLiteCountry/.

4.2) Decompress it and copy it into the 'reloaded' directory from step one.

5) Ensure that etded or et is called with the additional command line
arguments '+set fs_game reloaded' (in addition to the ones you already use!).


Windows
-------

1) Create a directory named 'reloaded' next to the 'etmain' directory in the
Enemy Territory installation directory. By default the game installation
directory is located at 'C:\Program Files\Wolfenstein - Enemy Territory'.

2) Copy the win32/qagame_mp_x86.dll file from the reloaded distribution to
the 'reloaded' directory created in step one.

3) If you have decided to use the reloaded distribution with Lua API support
you'll need the lua5.1.dll file located in the Enemy Territory installation
directory where ETDED.exe or ET.exe is located.

Important: Currently reloaded's qagame supports Lua 5.1.4.

3.1) Download the LuaBinaries for Windows from
http://luabinaries.luaforge.net/download.html (in most cases
lua5_1_4_Win32_dll8_lib.zip).

3.2) Unzip the downloaded archive and copy the lua5.1.dll file to your
Enemy Territory installation directory, beside ETDED.exe or ET.exe.

Hint: If you haven't access to the Enemy Territory installation
directory, e.g. a rented server, you have to ask your admin
to copy the necessary files for you.

4) To use the country flags feature, you will need the GeoIP.dat database file
located in the 'reloaded' directory from step one.

4.1) Download the compressed GeoIP database file GeoIP.dat.gz from
http://geolite.maxmind.com/download/geoip/database/GeoLiteCountry/.

4.2) Decompress it and copy it into the 'reloaded' directory from step one.

5) Ensure that ETDED.exe or ET.exe is called with the additional command line
arguments '+set fs_game reloaded' (in addition to the ones you already use!).


Mac OS X
--------

Sorry, Mac OS X support has been dropped for the server version of reloaded.


reloaded Client Installation
-------------------------
These are the pk3's in the release packagae
They are needed to make this mod work.

----------------------------------------------------------------------------------------------------------------------------------------------

HOW TO MAKE YOUR OWN SKINPACK:

If you want to create your own admin and memberskin pack this is fairly easy to do if you are familiar with ET skins from the past.

The pk3 you like to change is the:

zz_rel_am.pk3

In here you will find the skins if you open it with winrar or other zip progs.

I personally have always used Paint.net to make skins with, and the easy way to do it without needing to do any scripting at all is to load a picture directly from pk3 into your paint.net or whatever you use and then load the skin you want and copy and paste it over the picture you loaded from pk3. then press save.

When you go back to pk3 you will get a message, press yes on this and voila u have changed a skin.

Do remember that the pack you make must be on server and download space for this to work.

This way all clans can have their own skins.

---------------------------------------------

change "hats"

TODO!