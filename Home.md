This repository contains a collection of scripts used for image analysis in "[Variability within rare cell states enables multiple paths towards drug resistance](https://www.biorxiv.org/content/10.1101/2020.03.18.996660v2)" (Emert et al. 2020). Briefly, for this manuscript, we developed a methodology termed Rewind, which uses RNA FISH to label transcribed cellular barcodes and thereby identify the rare, primed melanoma cells that give rises to drug resistance. The following will describe our basic approach for finding the rare, primed cells in the barcode RNA FISH imaging data. 

For most experiments, we performed barcode RNA FISH using a modified HCR v3.0 protocol (see manuscript for details) then acquired tiled (~10% overlap between FOVs), scan images, in multiple fluorescence channels (DAPI, GFP and the barcode RNA FISH channel), and in a single Z-plane on a Nikon Ti-E running Elements acquisition control software. The acquired data is stored in a single .ND2 file (see exampleData folder for examples). Of note, we use the bfRead

After image acquisition, I run the function **autoAdjustScanND2.m** to generate contrasted and stitched micrographs that can be manually reviewed rapidly(see exampleData folder for examples). The parameters of this functions are the following:

### autoAdjustScanND2.m
#### Required parameters
* scanSize: 
* wavelength:  

#### Optional parameters
* inDir: 
* outDir:
  
