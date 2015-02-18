### Documentation: Accessing Relevant Files
[Using APOGEE Spectra](http://www.sdss.org/dr12/irspec/spectra/)

[APOGEE Parameter Catalogs](http://www.sdss.org/dr12/irspec/catalogs/): apogeeStar contains information needed to locate the combined spectra files (apStar files) in the SAS

[Data Model for APOGEE Spectra](http://data.sdss3.org/datamodel/files/APOGEE_REDUX/APRED_VERS/APSTAR_VERS/TELESCOPE/LOCATION_ID/apStar.html)

[Science Archive Server (SAS) For Bulk IR Spectra](http://data.sdss3.org/bulkIRSpectra)

[CAS](http://skyserver.sdss.org/dr12/en/tools/search/searchhome.aspx): search for objects matching certain criteria. If appropriate fields needed to search SAS are included in query, a button will automatically show up enabling you to get corresponding spectra from SAS. Can also use SQL Queries in CAS Jobs.

[Information on dowloading a large number of spectra](http://www.sdss.org/dr12/data_access/bulk/)


##### Other potentially useful information about the data:

[About Bitmasks](http://www.sdss.org/dr12/algorithms/bitmasks/): useful for the people who will write code to deal with flags; can actually include flag checking in the SQL query to CAS!




______________________________
##### Notes from previous experience w/ SDSS galaxy spectra:
*Downloading galaxy spectra from SkyServer*:

First used SkyServer query form to generate .csv file containing plate, MJD, fiber, and other quantities.
Wrote Python script to convert those values into filenames to feed to the wget command:

Legacy: wget -nv -r -nH --cut-dirs=7 -i spec_filenames.txt -B http://data.sdss3.org/sas/dr10/sdss/spectro/redux/26/spectra/

BOSS: wget -nv -r -nH --cut-dirs=7 -i spec_filenames.txt -B data.sdss3.org/sas/dr10/boss/spectro/redux/v5_5_12/spectra/

Plate and fiber numbers must be 4 digits (w/ leading 0s).

wget mirrored the file organization on the SDSS site: plate/spec-plate-mjd-fiber.fits. For the purpose of reading all specs into python, I found it easier to have all spectra in one folder. Did it manaually this time - how to automate in future?




*Manipulating the .fits files in iPython*:

import pyfits
fitsfile = pyfits.open(‘filename.fits')
fitsfile[0].header  # Prints the header
fitsfile[0].header[’TAGNAME’]  # Prints the contents of the TAGNAME key
fitsfile[1].data.columns  # HDU 1 contains the flux, loglambda, ivar, etc
fitsfile[2].data.columns  # HDU 2 contains various flags, though not all that are mentioned on the DR10 website