# Overall Structure
The core UIOPS platform structure is a semi-modular design that allows users to utilize any step of the process independently with any data file that conforms to the [compressed binary](https://github.com/jjjjfrench/UW-UIOPS/wiki/Compressed-Basefiles), [decompressed image](https://github.com/jjjjfrench/UW-UIOPS/wiki/Decompressed-Image-Files), [processed auto-analysis](https://github.com/jjjjfrench/UW-UIOPS/wiki/Processed-Auto-Analysis-Files), and [size distribution] file structures used by the package.

## Read Binary Step
The read binary step takes the [native compressed probe basefiles](https://github.com/jjjjfrench/UW-UIOPS/wiki/Compressed-Basefiles) and decompresses them into netcdf [image files](https://github.com/jjjjfrench/UW-UIOPS/wiki/Decompressed-Image-Files) built of data buffers that contain both particle images and header information slices.

## Image Processing Step
This step takes [decompressed image files](https://github.com/jjjjfrench/UW-UIOPS/wiki/Decompressed-Image-Files) and generates [auto-analysis files](https://github.com/jjjjfrench/UW-UIOPS/wiki/Processed-Auto-Analysis-Files) that store particle information (e.g. habit, rejection information, dimension, etc.) for each particle from the image files as well as location of the particles within the decompressed image file buffers.

## Size Distribution Step
This step takes [auto-analysis files](https://github.com/jjjjfrench/UW-UIOPS/wiki/Processed-Auto-Analysis-Files) and flight data arrays for true air speed (TAS) and flight time and generates 1 Hz [size distribution files] with specified bin geometries over the duration of the flight data arrays.