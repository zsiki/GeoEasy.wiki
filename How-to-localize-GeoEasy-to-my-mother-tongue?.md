Make a copy of the geo_easy.eng file using the iso language code of the new language, for example for Czeh the file name should be geo_easy.cze.

Open the new file in your favourite text editor (nano, vi, notepad++, etc.) and start the translation. The GeoEasy message file is a _tcl_ source file. You should translate the text between quotes in the assignment statements. In _tcl_ assignment statements start with _set_ reserved word.

You can check whether you made a syntax error if try to load the translated file in to the tcl shell:

```
tclsh geo_easy.cze
```

To be continued