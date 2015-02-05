### Relevant Papers 
[PCA of stellar spectra in SDSS](http://arxiv.org/abs/1001.4340)

[A Tutorial on PCA](http://arxiv.org/pdf/1404.1100.pdf)

[PCA and Neural Networks on stellar spectra](http://onlinelibrary.wiley.com/doi/10.1046/j.1365-8711.1998.01255.x/pdf)

### 'The Book'
[Yellow Book](http://gen.lib.rus.ec/search.php?req=Statistics%2C+Data+Mining%2C+and+Machine+Learning+in+Astronomy&lg_topic=libgen&open=0&view=simple&phrase=1&column=def) 


[Yellow Book : another link](http://bookzz.org/dl/2327283/15aadd)


### Notes on using databases : Astr597b course

[YouTube channel with Mario's lectures](https://www.youtube.com/playlist?list=PLl1A49UEOkK6hUgMTMnvVe5LCnx2lOo-f )

[ Mario's Lecture notes on databases](https://github.com/mjuric/ast597b/tree/master/lectures) - see especially lecture from 01-21 on databases.

### Notes on Accessing SDSS Files

[Data Model for APOGEE Spectra](http://data.sdss3.org/datamodel/files/APOGEE_REDUX/APRED_VERS/APSTAR_VERS/TELESCOPE/LOCATION_ID/apStar.html)

[Science Archive Server (SAS) For Bulk IR Spectra](http://data.sdss3.org/bulkIRSpectra)

[CAS](http://skyserver.sdss.org/dr12/en/tools/search/searchhome.aspx): search for objects matching certain criteria. If appropriate fields needed to search SAS are included in query, a button will automatically show up enabling you to get corresponding spectra from SAS. Can also use SQL Queries in CAS Jobs.

[Information on dowloading a large number of spectra](http://www.sdss.org/dr12/data_access/bulk/)

Basics of SDSS Spectra: http://www.sdss3.org/dr10/spectro/spectro_basics.php

______________________________
Downlaoding spectra from SkyServer:

First used SkyServer query form to generate .csv file containing plate, MJD, fiber, and other quantities.
Wrote Python script to convert those values into filenames to feed to the wget command:

Legacy: wget -nv -r -nH --cut-dirs=7 -i spec_filenames.txt -B http://data.sdss3.org/sas/dr10/sdss/spectro/redux/26/spectra/

BOSS: wget -nv -r -nH --cut-dirs=7 -i spec_filenames.txt -B data.sdss3.org/sas/dr10/boss/spectro/redux/v5_5_12/spectra/

Apparently plates > 3000 are BOSS, <3000 are Legacy. Plate and fiber numbers must be 4 digits (w/ leading 0s).
How do I specify which plates I want in my SkyServer query (e.g. all Lecacy plates)? Could use SQL...

wget mirrored the file organization on the SDSS site: plate/spec-plate-mjd-fiber.fits. For the purpose of reading all specs into python, I found it easier to have all spectra in one folder. Did it manaually this time - how to automate in future?

____________________________
Manipulating the .fits files in iPython:

import pyfits
fitsfile = pyfits.open(‘filename.fits')
fitsfile[0].header  # Prints the header
fitsfile[0].header[’TAGNAME’]  # Prints the contents of the TAGNAME key
fitsfile[1].data.columns  # HDU 1 contains the flux, loglambda, ivar, etc
fitsfile[2].data.columns  # HDU 2 contains various flags, though not all that are mentioned on the DR10 website

Interpolating spectra to common wavelength grid: 
- how to choose range of wavelength grid? arbitrarily chose a narrow range
- best way to resample? simple interpolation is missing some of the variation...