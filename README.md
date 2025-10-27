# Kate Knowles Work Sample - Golden Gate National Parks Conservancy
### October 26, 2025

## Work origin
This work sample is inspired by research I did at the University of Virginia, studying intra-urban air pollution and the distribution of Nitrogen Dioxide across neighborhoods of varying socioeconomic status in the city of Charlottesville. This is a simplified version, using [NASA's TEMPO satellite data](https://search.earthdata.nasa.gov/search/granules?p=C2930725014-LARC_CLOUD&pg[0][v]=f&pg[0][gsk]=-start_date&g=G3731898238-LARC_CLOUD&fs10=Nitrogen%20Oxides&fsm0=Air%20Quality&fst0=Atmosphere&lat=37.9733601&long=-73.19739053923557&zoom=4.441757867034421) in place of the high resolution self collected NO2 concentrations I used at the time. I also chose to zoom out to include Albemarle County in addition to the City of Charlottesville to account for the lower data resolution and am using Python instead of the original combination of MATLAB and ArcMap for the analysis and data visualization. 

## What I learned
During the original iteration of this research, I learned a great deal about developing data sampling methodology, cleaning data (something I did not include in this example), combining data from different sources, and the basics of statistical analysis. Coming back to this topic over the weekend, I was happily surprised by how much easier this felt, applying the Python skills I have developed over the past six years to this project. In the role of GIS and Data Manager, I would bring the data sampling and cleaning experience I gained in my original work at UVA, as well as the Python and R skills I have developed since.

## Plots
![Map of nitrogen dioxide concentration in Charlottesville, VA](code/outputs/plots/no2_map.png)
![Scatter plot of nitrogen dioxide concentration and white population share by tract](code/outputs/plots/no2_pct_white_scatter.png)

## Directory
code/work_sample.ipynb - Python notebook with code that loads and transforms data, calculates correlation statistics, and creates plots of data. 
code/outputs/plots - One scatter plot showing the relationship between white population share and NO2 concentration and one map of NO2 concentration.
code/outputs/shapefile - Shapefile with tract polygons and all demographic data and mean NO2 concentrations used in the analysis.
data - Input data

## Data Sources
[NASA's TEMPO satellite data](https://search.earthdata.nasa.gov/search/granules?p=C2930725014-LARC_CLOUD&pg[0][v]=f&pg[0][gsk]=-start_date&g=G3731898238-LARC_CLOUD&fs10=Nitrogen%20Oxides&fsm0=Air%20Quality&fst0=Atmosphere&lat=37.9733601&long=-73.19739053923557&zoom=4.441757867034421) for nitrogen dioxide concentrations.
[National Historical Geographic Information System (NHGIS)](nhgis.org) for tract-level race counts and tract boundary files.    
Jonathan Schroeder, David Van Riper, Steven Manson, Katherine Knowles, Tracy Kugler, Finn Roberts, and Steven Ruggles. 
        IPUMS National Historical Geographic Information System: Version 20.0 
        2020 Census: DHC - P & H Tables [Blocks & Larger Areas]. Minneapolis, MN: IPUMS. 2025. 
        http://doi.org/10.18128/D050.V20.0