**Update**
From version 3.1 _home_ registry entry is not set anymore.

When you run GeoEasy set up on a Windows machine it creates a registry entry in HKEY_LOCAL_MACHINE\SOFTWARE\GeoEasy called _home_ with the installation folder. The version installed later will overwrite the _home_ registry entry and the first version will not work. Using **regedit** you can remove this registry entry and both version will work.