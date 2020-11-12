This repository contains a collection of scripts used for image analysis in "[Variability within rare cell states enables multiple paths towards drug resistance](https://www.biorxiv.org/content/10.1101/2020.03.18.996660v2)" (Emert et al. 2020). Briefly, for this manuscript, we developed a methodology termed Rewind, which uses RNA FISH to label transcribed cellular barcodes and thereby identify the rare, primed melanoma cells that give rises to drug resistance. The following will describe our basic approach for finding the rare, primed cells in the barcode RNA FISH imaging data. 

For most experiments, we performed barcode RNA FISH using a modified HCR v3.0 protocol (see manuscript for details) then acquired tiled (~10% overlap between FOVs), scan images, in multiple fluorescence channels (DAPI, GFP and the barcode RNA FISH channel), and in a single Z-plane on a Nikon Ti-E running Elements acquisition control software. The acquired data is stored in a single .ND2 file ((due to Github file size limits, example output data are available on Dropbox at this [link](https://www.dropbox.com/s/0pats8d5jpgl1i1/20191230_125341_581__ChannelCY5%2CYFP%2CDAPI_Seq0000.nd2?dl=0)). Of note, we use the Bio-Formats software from the Open Microscopy Consortium to read .ND2 files into Matlab. 

After image acquisition, I run the function **autoAdjustScanND2.m** to generate contrasted and stitched micrographs that can be manually reviewed rapidly (example output data are available on Dropbox at this [link](***)). 

Of note, **autoAdjustScanND2.m** and many other scripts in this repository use bfmatlab software to read .ND2 files into Matlab. This software can be downloaded from the [Open Microscopy Consortium](https://www.openmicroscopy.org/) [here](https://docs.openmicroscopy.org/bio-formats/6.3.1/users/matlab/) and is also copied in this repository under [bfmatlab](bfmatlab/). Add this directory to your MATLAB path before running the image analysis scripts described below. Note that you may see a Java error that says: 
"log4j:WARN No appenders could be found for logger (loci.formats.ClassList).
log4j:WARN Please initialize the log4j system properly."  
when first running a bfmatlab function in a new MATLAB session. In my experience, the script should still run properly.  

The parameters of **autoAdjustScanND2.m** are the following:

#### Required parameters
* scanSize: 
* wavelength:  

#### Optional parameters
* inDir: 
* outDir:
  
