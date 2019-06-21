You can find the _Other parameters_ option in the _File_ menu of the GeoEasy main window. The available masks are listed after the _Default_fieldbook mask_ and _Default coordinate mask_. Selecting another mask will change the default only for the actual session. Save parameters to change default permanently.

An alternative solution to edit geo_easy.msk file. Search for _geoMaskDefault_ and _cooMaskDefault_ and change the value. For example to make levelling mask and fix to default:

> set geoMaskDefault {levelling}
> ...
> set cooMaskDefault {fix}