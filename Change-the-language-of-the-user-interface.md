GeoEasy detects the local setting of the operating system in the default configuration (e.g. when the _geoLang_ variable in the geo_easy.msk file is set to _default_). There are three different methods to change the default language of the program.

1st
On Windows operating system you can change the properties of the staring icon on the desktop. Click on the icon with right mouse button and select Properties from the popup menu. On the Shortcut tab extend the Target field with --lang __language__. For example to start in English independent from the language of the operating system:

```
C:\GeoEasy\GeoEasy64.exe --lang eng
```

2nd
Starting GeoEasy from the command line you can select the language using command line parameter:

```
GeoEasy --lang hun
```

The available languages in version 3.1.3 are eng/hun/ger/cze/rus/esp. 

3rd 
In the geo_easy.msk file you can set the default language different from the
 OS language. Replace _default_ to any of the supported languages in the 

```
set geoLang {default}
```

line.

**Update** The _-lang_ command line switch is depricated after 3.1.1 version please use _--lang_.