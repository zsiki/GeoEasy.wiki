_cs2cs_ (a command line utility of the proj library) is used to export to other spatial reference system. In the default configuration (because of easy usage on Windows) _cs2cs_ executable is searched in the GeoEasy installation directory and not found. You should edit geo_easy.msk (GeoEasy configuration) change the line:

```
set cs2csProg {./cs2cs}
```

Remove the actual directory

```
set cs2csProg {cs2cs}
```

It will work if _cs2cs_ is in a directory which is on the PATH. Otherwise the full path to the _cs2cs_ have to define in the config file:

```
set cs2csProg {/usr/bin/cs2cs}
```

There is a third solution without changing the original configuration. Create a symbolic link in the GeoEasy directory to the cs2cs executable:

```
ln -s /usr/bin/cs2cs ./cs2cs
```

This issue was reported by Vilmos Bozsik