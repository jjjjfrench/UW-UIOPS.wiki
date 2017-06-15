# Image Files
The decompressed image files are netcdf files with time of image buffer as the primary record dimension and contain image buffers of specified probe block length and width as well as time information.

## Dimensions
- time: Record dimension. Time increments once for each buffer.
- ImgRowlen: Buffer row dimension. Can be thought of the width of one buffer slice.
- ImgBlocklen: Buffer block length in slices.

## Variables
### Time Variables
All time variables share time as their only dimension and thus correspond represent image buffer times.
- year (short)
- month (byte)
- day (byte)
- hour (byte)
- minute (byte)
- second (byte)
- millisec (short)
- wkday (byte)
### Data Variable
- data (int): Dimensions are time, ImgRowlen, and ImgBlocklen. For a specified time, the data from all row and block position indices for that time make up a single image buffer with corresponding absolute time stored in the time variables for that time index.