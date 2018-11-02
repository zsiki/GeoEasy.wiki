GeoEasy detects the local setting of the operating system in the default configuration (e.g. when the geoLang variable in the geo_easy.msk file is set to default).

Starting GeoEasy from the command line you can select the language using command line parameter:

```
GeoEasy -lang hun
```

The available languages in version 3.1 are eng/hun/ger. From version 3.1.1 _--lang_ parameter can also be used.
 
In the third line of the geo_easy.msk file you can set the default language different from the
 OS language. Replace _default_ to any of the supported languages.

**Update** From version 3.1 _--lang_ command line switch can also be used beside _-lang_.