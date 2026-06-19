Readme for Bahadori++_2018_Geosphere

This is a copy of a processed file associated Bahadori et al. (2018). It has been processed from the topography field (available in the supplement of the paper) using the following commands:

gmt xyz2grd topography_field_15.0_MA.dat -I0.1d -R-180/180/-90/90 -Gtopography_15Ma.nc -fg -V
gmt grdfilter topography_15Ma.nc -Gtopography_15Ma-filt.nc -Fm25 -I0.1d -R-180/180/-90/90 -D4 -V

Full reference: 
Bahadori, A., Holt, W.E., and Rasbury, E.T., 2018, Reconstruction modeling of crustal thickness and paleotopography of western North America since 36 Ma: Geosphere, v. 14, no. 3, p. 1207–1231, https://doi.org/10.1130/GES01604.1.