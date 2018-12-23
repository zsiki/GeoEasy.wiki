From version 3.1.1 besides GeoEasy data sets, tcl scripts can be specified from the command line. These scripts are executed after initialization in the order you define them. This may be a smart alternative to customize _geo\_easy.msk_.
 
If you customize _geo\_easy.msk_ file, your changes are lost after the installation of a new version. While your startup script can be in any folder on your machine and easier to preserve.

For example if you would like two decimals in the **Calculation results** window create the following script and add it to the command line.

> \# startup.tcl file for GeoEasy
>
> global decimals
>
> set decimals 2

And start GeoEasy on Linux (depending on your installation style):

> ./geo_easy.tcl startup.tcl         _or_
>
> GeoEasy startup.tcl                _or_
>
> geoeasy startup.tcl

In case of Windows customize the desktop icon of GeoEasy and add your start up script.