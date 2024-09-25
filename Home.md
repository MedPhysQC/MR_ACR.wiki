# MR_ACR analysis module for WAD‐QC2
## Summary
This module analyzes series of the MR ACR phantom. Series analysis include SNR, geometry (phantom diameter and length), image uniformity, ghosting and B0-homogeneity. These metrics are all calculated from the "plain" water images of the ACR phantom. The module may be used for other phantoms if configuration parameters are adjusted.

## Status
Testing of release candidates

## Dependencies
### Packages (apt/yum)
None
### Packages (pip)
* numpy
* scipy
* skimage
* matplotlib
* pydicom

## Acquisition protocol
TODO

## Selector
TODO

### input data
The module is intended for use in dicom_study mode.

### config / runtime parameters
The config mainly serves two purposes:
1. Series selection is implemented in each submodule and must be configured. Each submodule has a separate section in the config. Depending on the submodule, a variety of criteria may be configured, such as Series Description, number of images in the series, and the image to analyze within that series.
1. analysis parameters, such as ROI size and position, type of B0 map etc. These are specific for each submodule and may be tuned to e.g. phantom dimensions.

### meta / constraints for results
The values in the meta should be adjusted for your specific scanner and scanner software version.

### rules
Selection rules should be suitable to select the study (i.e. exam), thus should be non-specific at the series level.

## analysis / results
TODO
