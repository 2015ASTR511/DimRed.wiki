## Tasks for the week of 3/2 - 3/9

1. Data analysis:
  - Anyone interested in working on the analysis should become familiar with the data if you have not done so already; see links on the “Accessing APOGEE Spectra” wiki page.
  - Finalize cuts/masking procedure. Compare with other group. Should we do any masking at the pixel level?
  - Run our PCA code on subsamples of spectra from the full dataset, selected in narrow bins of Teff.
  - Run the test Zeljko suggested to make sure that masking doesn't affect PCA result

2. Introduction:
  - Keep working on the Introduction section of the paper. 

#### Completed Tasks: 

**3/2**: Grace wrote code to save arrays of spectra, flags, and indices corresponding to rows in the allStar table in 100K wide bins in Teff. These files are in `/astro/store/scratch/tmp/DimRed/dataChunks/`. Code currently running, can test PCA on Teff chunks any time now. A 20G file of all spectra exists (spectra.npz), but causes memory issues when loaded in Python.

Jake added triangle plot to the PCA_APOGEE notebook to show correlations between eigencoefficients.

Grace added a notebook to test PCA on one chunk of spectra (no flagging done; 4000K < Teff < 4100K, 2888 spectra). Don't think that the recovered PCs are meaningful; they seem to only reflect noise at the edges of masked regions. Still need to figure out best way to mask the chip gaps and normalize input spectra.

http://nbviewer.ipython.org/github/2015ASTR511/DimRed/blob/master/Analysis/PCA_AllData.ipynb

**3/3**: Found that parameters are not correctly aligned with spectra due to filename ordering and naming issues (which Diana fixed); currently running code to re-make the chunks of spectra binned in Teff. Re-ran the notebook to analyze one chunk of data binned correctly in Teff. Looks like we may want to try manifold learning...

**3/5**: Grace made another PCA notebook that shows the same analysis but with all stars with any bit set in the StarFlag bit mask removed from the sample. Much cleaner; appears to be a gradient in [Fe/H] in the space of eigencoefficients. 

http://nbviewer.ipython.org/github/2015ASTR511/DimRed/blob/master/Analysis/PCA_AllData_RemoveFlags.ipynb

Also very quickly tried out manifold learning (Locally Linear Embedding, NMF), but didn't get any interesting or meaningful results.



## Tasks for the week of 2/23 - 3/2
1. Data analysis: 
  - Anyone interested in working on the analysis should become familiar with the data; see links on the “Accessing APOGEE Spectra” wiki page.
  - Figure out how to deal with masking, rejecting bad spectra, etc.
  - ~~Get PCA working properly.~~
  - ~~Make a plot of the learning dataset transformed into the space of the first two PCs, color coded by quantities of interest (metallicity, T_eff, log(g)).~~
  - Run the test Zeljko suggested to make sure that masking doesn't affect PCA result
  - ~~Make the 4-D plot looking for correlations between [Fe/H], [alpha/H] and 2 PCs.~~ Need to use full sample, taking narrow bins in T_eff. Figure out how to construct list of filenames for input to wget command.

2. Introduction:
  - Got a draft of the background information on APOGEE and science drivers for doing PCA on stellar spectra (Chris) : available on the sharelatex link (NB very preliminary, I'm not sure what we're doing exactly, so it's kind of nebulous. I followed Hartmann+2015 about APOGEE, and Shlens+2014, McGurk+2010 about PCA. What is kind of a problem atm is that some of the APOGEE technical papers that Hartmann refers to have not yet been written (eg. Wilson+2015). I'm sure they will appear at arxiv at some point (or adsabs or google... ). I gather that what we are doing mirrors what McGurk+2010 did with SDSS spectra, doing PCA to reduce the dimensionality of the data, look for correlations which would be more free from mixing various statistical and systematic errors that such correlations would be prone to without PCA. In the very early days PCA was helpful to just make it computationally possible to analyze multiple spectra and store them easily (hence dimensionality reduction, like for JPEG image format). Now however, storage or processing is not that much of an issue, but I thought that LSST pipeline would surely benefit from ability to determine  'on-the-fly' a lot more about a given spectrum than what otherwise may require analysis, fitting, etc., and thus speed-up the way in which telescope responds to spectral variations in real time.  
: sorry for a longish comment. I'll work on it more. (Chris)

3. Data access and storage: 
  - ~~Once we are sure that PCA is giving us reasonable results for learning data, need to figure out how to efficiently download all .fits files.~~
  - Look into efficient ways to read large numbers of .fits files into Python; this will take a LONG time just using pyfits.

#### Completed Tasks: 

**2/25**: Grace added code to reject spectra that have any "and starflag" set, make a scree plot, and plot the data transformed into the lower-dimensional space of PCs color coded by [Fe/H], Teff, and log(g). Also added SQL query to get the relevant data. Moved code to an iPython Notebook to facilitate sharing plots: http://nbviewer.ipython.org/github/2015ASTR511/DimRed/blob/master/InitialExperiments/PCA_APOGEE.ipynb

**Important Note**: git is not very good at dealing with conflicts in iPython Notebooks, so make sure you always pull from the repo before editing the notebook and commit your changes often!

**2/27**: Jake modified the astroML color plot code for use in this project. Right now plotting [Fe/H] vs. [alpha/Fe] and PC2 vs. PC1. We'll want to adjust the color scaling to bring out trends. More tweaking forthcoming. Check out the plots on the PCA_APOGEE ipython notebook!  
Update 2/28: created make_color_plot() function and showed some example plots that can be made. Colors will still need to be tweaked when more stars are plotted. 

**2/28**: Grace (with help from John L) generated a list of all apStar filenames to pass to wget command. As of 4pm, wget is chugging away, downloading spectra to `/astro/store/scratch/tmp/DimRed/apStar/`. Should have plenty of space on scratch disk - 1.2T available, expect ~100-200G when all spectra are downloaded.

Chris started on the Introduction and Methods sections of the paper, with references.
  
#### Status on 2/24:

Grace added code to the repo to read in the "learning dataset" of ~200 .fits files, generate an array of spectra, and run PCA on that set. A SQL query to get a list of metallicities in the same order as those filenames was also added; this can be modified to get other quantities of interest from CAS. 

Diana added code to attempt at handling gaps in the spectra. Tried a few methods: 1) identify common gaps (chip gaps) amongst all spectra and fill them in with values drawn from Gaussian distribution centered around median of each spectrum. 2) identify gaps in each spectrum, fill in w/values drawn from normal distribution 3) mask out portions of spectrum where bad data exists for >5% of population 