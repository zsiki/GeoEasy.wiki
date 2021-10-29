GeoEasy detects the local setting osf the operating system in the default configuration (e.g. when the _geoLang_ variable in the geo_easy.msk file is set to _default_).

Starting GeoEasy from the command line you can select the language using command line parameter:

```
GeoEasy --lang hun
```

The available languages in version 3.1.3 are eng/hun/ger/cze/rus/esp. From version 3.1.1 _--lang_ parameter can also be used.
 
In the geo_easy.msk file you can set the default language different from the
 OS language. Replace _default_ to any of the supported languages in the 

```
set geoLang {default}
```

line.

**Update** The _-lang_ command line switch is depricated please use _--lang_.