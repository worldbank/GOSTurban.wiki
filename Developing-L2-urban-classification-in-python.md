The L1 urban classification has three levels of urban classification:
1. High density urban (HD) -  minimum population density 1500/km2, total settlement population: 50000
2. Urban clusters (Urban) - minimum population density 300/km2, total settlement population: 5000

This classification is taken further in the [DEGURBA classification](https://ghsl.jrc.ec.europa.eu/degurbaDefinitions.php) (L2). Details on the complete methodology can be [found here](https://ec.europa.eu/eurostat/documents/10186/11395216/DEGURBA-manual.pdf/3a6bab6a-3fb1-4261-ad5b-e604cb67dc0d):

|Class|Name|Pop Density|Total Pop|Distance|Notes|
|---|----|-----------|---------|--------|-----|
|30|Urban Centre|>1500|>50000| | hole-smoothed |
|23|Urban cluster, town, dense urban cluster|>1500|>5000| | not type 30|
|22|Urban cluster, town, semidense urban cluster|>300|>5000| farther than 3km from 23 or another 22 |  |
|21|Urban cluster, suburb|>300|>5000| within 3km of 23 or another 22 | |
|13|Rural cluster|300|>500, <5000| | |
|12|Low density|50| | | |
|11|Very low density|remainder| | | |

# Concerns with code

The DEGURBA code has been [replicated in python](https://github.com/worldbank/GOST_Urban/blob/main/src/UrbanRaster.py#L40); the results are very similar, although not perfect. Note that this analysis relies solely on the population grid, it does not consider the built-area dataset. This is a decision made both to simplify the code, and to simplify replication.

When exploring the results and the original data, there are a number of questions that arise, see the comparison of three maps below

1. The comparison between the datasets at 1km are very similar. There are a couple issues, but before I go digging into the reasons, I want to make sure I am working on the correct data. **Could you let me know where the authoritarian population and GHS-SMOD data can be downloaded**?
2. The issues in the python code seem to mostly be related to the distance calculations for classes 21 and 22. As I play around with the code, I wonder how you deal with queen's case contiguity when calculating distances.
### GHS SMOD Original
![GHS SMOD original data produced by EC](https://github.com/worldbank/GOST_Urban/blob/main/Documents/ACCRA_GHSSMOD_Original.png)
### GHS SMOD produced from Python code at 1km
![GHS SMOD produced from Python code at 1km](https://github.com/worldbank/GOST_Urban/blob/main/Documents/ACCRA_GHSSMOD_Python_1K.png)
### GHS SMOD produced from Python code at 250m
![GHS SMOD produced from Python at 250m](https://github.com/worldbank/GOST_Urban/blob/main/Documents/ACCRA_GHSSMOD_Python_250m.png)