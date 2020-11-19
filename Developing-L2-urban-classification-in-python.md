The L1 urban classification has three levels of urban classification:
1. High density urban (HD) -  minimum population density 1500/km2, total settlement population: 50000
2. Urban clusters (Urban) - minimum population density 300/km2, total settlement population: 5000

This classification is taken further in the [DEGURBA classification](https://ghsl.jrc.ec.europa.eu/degurbaDefinitions.php) (L2):

|Class|Name|Pop Density|Total Pop|Distance|Notes|
|---|----|-----------|---------|--------|-----|
|30|Urban Centre|>1500|>50000| | hole-smoothed |
|23|Urban cluster, town, dense urban cluster|>1500|>5000| | not type 30|
|22|Urban cluster, town, semidense urban cluster|>300|>5000| farther than 3km from 23 or another 22 |  |
|21|Urban cluster, suburb|>300|>5000| within 3km of 23 or another 22 | |
|13|Urban Centre|300|>500, <5000| | |
|12|Urban Centre|50| | | |
|11|Urban Centre|remainder| | | |

# Concerns with code

The DEGURBA code has been [replicated in python](https://github.com/worldbank/GOST_Urban/blob/main/src/UrbanRaster.py#L40); the results are very similar, although not perfect. Note that this analysis relies solely on the population grid, it does not consider the built-area dataset. This is a decision made both to simplify the code, and to simplify replication.

When exploring the results and the original data, there are a number of questions that arise.

1. 