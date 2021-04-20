# File formats
ARDF Manager uses various file formats to ensure the support for import and exports for further processing.

## General information
* The accepted encoding is UTF-8.
* Gender is 0 for man and 1 for woman
* The names of the categories are specified in the settings. The names have to be the same as the ones in the import file.

## Import
For import, ARDFManager uses CSV files with a semicolon as a separator.  The values with *are obligatory and can not be left blank, otherwise, the import won't be successful.

### Categories import format

### Competitors import format
Either the category or gender and year of birth have to be filled ( the category would be decided automatically). In case of conflict, the app will ask for specifications. **There is an empty column between Country/Club and Start number - this is to ensure compatibility for another ARDF software.**

**Format ** [SINumber*; Name*; Surname*; Category*; Gender; Year of birth; Callsign; Country/club; _blank column_; Start number; Index] 

* Example row (Everything filled): 6051614;Anna;Karenina;D19;2002;OK1ABC;FOX;;20; FOX0201
* Example row (Specified category): 123532;Jan;Novak;M20;;;CZE;;40;ASP9645
* Example row (Specified gender and YOB): 123532;Dan;Vzorový;;0;1996;OK2AXD;GBM;;3;GBM9605

## Export
With competitors and categories, the export is either in CSV or in the .txt file. The format is the same as the import format. 

##  Results export
ARDF Manager offers various export formats - CSV, PDF, .txt.

### CSV export format

### PDF export format
The format can be adjusted in the general settings, by default it exports as following:
[Place; Name; Time; Fox number; Club; Index]



