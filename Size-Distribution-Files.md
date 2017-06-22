# Size Distributions
Generated size distribution files are 1 Hz files containing particle size distribution information. They are generated from [auto-analysis files](https://github.com/jjjjfrench/UW-UIOPS/wiki/Processed-Auto-Analysis-Files) (for particle data) and flight files (for TAS and time data).

## Dimensions

 Name | Description 
--- | ---
 CIPcorrlen | Bins 
 CIParealen | Area ratio bins 
 Time | 1 second time locations 
 Habit | Particle habits 

## Variables

Name | Dimension(s) | Description
--- | --- | ---
time | Time | Time in HHMMSS
bin_min, _max, _mid | CIPcorrlen | Min, max, and mid point of bin locations (mm)
bin_dD | CIPcorrlen | Width of bin (mm)
conc_minR | Time, CIPcorrlen | Bin normalized concentration using max dimension (cm-4)
area | Time, CIPcorrlen, CIParealen | Bin and area ratio normalized concentration using max dimension (cm-4)
conc_AreaR | Time, CIPcorrlen | Size distribution using area-equivalent diameter (cm-4)
n | Time | Total number concentration (cm-3)
total_area | Time, CIPcorrlen | Projected area (extinction) (mm2/cm4)
mass | Time, CIPcorrlen | mass using m-D relations (g/cm4)
habitsd | Time, CIPcorrlen, Habit | Bin normalized concentration using max dimension with habit (cm-4)
re | Time | Effective radius (mm)
ar | Time | Area ratio
massBL | Time, CIPcorrlen | Mass using Baker and Lawson method (g/cm4)
Reject_ratio | Time | Rejected particle ratio
vt | Time, CIPcorrlen | Mass-weighted terminal velocity (g/cm4)
Prec_rate | Time, CIPcorrlen | Precipitation Rate (mm/hr)
habitmsd | Time, CIPcorrlen, habit | Mass size distribution with habit (g/cm4)
Calcd_area | Time, CIPcorrlen | Particle area calculated using A-D relations (mm2/cm4)
count | Time, CIPcorrlen | Number count for partial images without any correction (cm-3)
