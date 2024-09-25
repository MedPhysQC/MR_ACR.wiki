# MR_ACR analysis module for WAD‐QC2
## Summary
This module is intended to analyze series of the MRI ACR large phantom. Series analysis include SNR, geometry (phantom diameter and length), image uniformity, ghosting and B0-homogeneity. These metrics are all calculated from the "plain" water images of the ACR large phantom. The module may be used for other phantoms, including the small ACR phantom, if configuration parameters are adjusted.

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
The acquisition protocol is prescribed by the ACR manual, which can be downloaded [from the ACR website](https://www.acr.org/-/media/ACR/Files/Clinical-Resources/QC-Manuals/MR_QCManual.pdf). Basically this is a multi-slice 2D acquisition with 11 slices and 1x1 mm in-plane spatial resolution. Slice thickness equals 5 mm and slices have 5 mm gap.
Notes for specific submodules:
* Standard protocol series may be used for GeometryXY (gradient amplitude calibration). Note that these images should be corrected for gradient non-linearity in 2D (not 3D), and parallel imaging may be used. Sufficiently high readout bandwidth should be used to avoid excessive geometrical distortion due to B0 inhomogeneity.
* SNR, 

## Selector
TODO

### input data
The module is intended for use in dicom_study mode.

### config / runtime parameters
The config mainly serves two purposes:
1. Series selection is implemented in each submodule and must be configured. Each submodule has a separate section in the config. Depending on the submodule, a variety of criteria may be configured, such as Series Description, number of images in the series, and the image to analyze within that series.
1. analysis parameters, such as ROI size and position, type of B0 map etc. These are specific for each submodule and may be tuned to e.g. phantom dimensions.
The config files provided with the factory modules for GE, Philips and Siemens scanners are intended for use with the large ACR phantom.

### meta / constraints for results
The values in the meta should be adjusted for your specific scanner and scanner software version.

### rules
Selection rules should be suitable to select the study (i.e. exam), thus should be non-specific at the series level.

## analysis / results
TODO
