# Exercise 4 - GIS

The task is very simple using Geopandas.

```
import geopandas as gpd

%matplotlib inline     # this is for Jupyter notebooks, remove if not using

world_m = gpd.read_file('world_m.shp')
cities = gpd.read_file('cities.shp')
base = world_m.plot();
cities.plot(ax=base, marker='o', color='red', markersize=5);

# the above plots all cities in the Gulf of Guinea because the world_m data is in 
# Mercator projection ("WGS_84_World_Mercator" in world_m.prj) and the cities are 
# in "GCS_WGS_1984" (see cities.prj)

# let's convert cities to Mercator (epsg=3395); see http://spatialreference.org/

cities_mercator = cities.to_crs(epsg=3395)

cities_mercator.plot(ax=base, marker='o', color='orange', markersize=5);
# this time the cities (orange) are in the right places!
```

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/pasted_image_at_2017_09_18_03_02_pm.png)

The red dot shows all the cities in the Gulf of Guinea whereas the orange dots are
the correct locations.