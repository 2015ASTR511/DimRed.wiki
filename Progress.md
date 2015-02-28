## Tasks for the week of 2/23 - 3/2
1. Data analysis: 
  - Anyone interested in working on the analysis should become familiar with the data; see links on the “Accessing APOGEE Spectra” wiki page.
  - Figure out how to deal with masking, rejecting bad spectra, etc.
  - Get PCA working properly.
  - ~~Make a plot of the learning dataset transformed into the space of the first two PCs, color coded by quantities of interest (metallicity, T_eff, log(g)).~~
  - Run the test Zeljko suggested to make sure that masking doesn't affect PCA result
  - Make the 4-D plot looking for correlations between [Fe/H], [alpha/H] and 2 PCs. Need to use full sample, taking narrow bins in T_eff. Figure out how to construct list of filenames for input to wget command.

2. Introduction:
  - Get a draft of the background information on APOGEE and science drivers for doing PCA on stellar spectra.
    - NB: feel free to collaborate with the people on the other team!

3. Data access and storage: 
  - Once we are sure that PCA is giving us reasonable results for learning data, need to figure out how to efficiently download all .fits files.
  - Look into efficient ways to read large numbers of .fits files into Python; this will take a LONG time just using pyfits.

#### Completed Tasks: 

2/25: Grace added code to reject spectra that have any "and starflag" set, make a scree plot, and plot the data transformed into the lower-dimensional space of PCs color coded by [Fe/H], Teff, and log(g). Also added SQL query to get the relevant data. Moved code to an iPython Notebook to facilitate sharing plots: http://nbviewer.ipython.org/github/2015ASTR511/DimRed/blob/master/InitialExperiments/PCA_APOGEE.ipynb

2/27: Jake modified the astroML color plot code for use in this project. Right now plotting [Fe/H] vs. [alpha/M] and PC2 vs. PC1. We'll want to adjust the color scaling to bring out trends. More tweaking forthcoming. Check out the plots on the PCA_APOGEE ipython notebook!  
* Update 2/28: created \texttt{make_color_plot()} function and showed some example plots that can be made. Colors will still need to be tweaked when more stars are plotted. 

**Important Note**: git is not very good at dealing with conflicts in iPython Notebooks, so make sure you always pull from the repo before editing the notebook and commit your changes often!

#### Status on 2/24:

Grace added code to the repo to read in the "learning dataset" of ~200 .fits files, generate an array of spectra, and run PCA on that set. A SQL query to get a list of metallicities in the same order as those filenames was also added; this can be modified to get other quantities of interest from CAS. 

Diana added code to attempt at handling gaps in the spectra. Tried a few methods: 1) identify common gaps (chip gaps) amongst all spectra and fill them in with values drawn from Gaussian distribution centered around median of each spectrum. 2) identify gaps in each spectrum, fill in w/values drawn from normal distribution 3) mask out portions of spectrum where bad data exists for >5% of population 