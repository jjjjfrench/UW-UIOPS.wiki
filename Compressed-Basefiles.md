# Compressed Basefiles
The native compressed probe basefile structure is dependent on the probe and on-board computer system (as well as immediate post-flight data processing). The general groups of basefiles structures are for the [SPEC](http://www.specinc.com/instrumentation), [PMS](https://www.eol.ucar.edu/raf/Bulletins/B24/2dProbes.html), [DMT](http://www.dropletmeasurement.com/products/airborne), and SEA probes with some unique exceptions.

## SPEC Probes
[2DS] and HVPS supported. Basefiles appended with .2DS are compressed following the description in the [2DS Manual](http://www.specinc.com/sites/default/files/software_and_manuals/2D-S_Technical%20Manual_rev3.1_20110228.pdf "2D-S Manual").

## DMT Probes
[CIP] and PIP basefiles are compressed according to the the documentation in their respective [manuals](http://www.dropletmeasurement.com/resources/manuals-guides#Data "DMT Manuals")

## PMS Probes
[2DP] and [2DC] basefiles are expected in [PMS .2d format](https://www.eol.ucar.edu/content/pms-2d-raw-data-format "PMS-2D Raw Data Format").

## SEA Probes
Basefiles for all SEA platform probes are expected to follow the format used on MC3E using UND Citation.

## CIP Grayscale Probe
[CIP-GS] compressed basefiles differ slightly from CIP basefiles and are described in the [DMT Image Probe Data Manual](http://www.dropletmeasurement.com/sites/default/files/ManualsGuides/PADS2/DOC-0201%20Rev%20B%20Image%20Probe%20Data%20Reference%20Manual.pdf "Data Reference Manual"). Basefiles for processing are expected in grayscale csv, image index, and image files within the datetime subdirectory.