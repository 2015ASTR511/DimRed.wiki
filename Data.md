## All apStar files

The apstar .fits files and the aspcapStar .fits table will be on the scratch disk at 

`/astro/store/scratch/tmp/DimRed`

## Sample of 265 stellar spectra

Use spectra from single plate number to normalize initial analysis across group members.

[SDSS data query page](http://data.sdss3.org/advancedIRSearch)

"Search type" tab, then put in field 4558 and make sure to choose "Combined" just above the Field box to get the apStar files.  Get all spectra fits files in the plate. (Should total 265 fits files)

#### Game plan:

Read in, combine, and perform PCA (via astroML or scikit-learn) analysis on 265 spectra. 