There are two sources data that field-campaigner use.

### 1. Overpass Provider

This data is provided by overpass, to query from overpass api these parameters are used: 
* Feature : the type of feature to extract e.g. buildings, roads, highway, etc.
* Polygon : polygon of the area 

Example of query : 
```
[out:json];
(node
	["building"]
	(poly:"-7.3597429198273145 112.38464355468751 -7.561269314400291 112.39288330078126 -7.5803277913301415 112.62084960937501 -7.29981189306648 112.59613037109376 -7.3597429198273145 112.38464355468751");
way
	["building"]
	(poly:"-7.3597429198273145 112.38464355468751 -7.561269314400291 112.39288330078126 -7.5803277913301415 112.62084960937501 -7.29981189306648 112.59613037109376 -7.3597429198273145 112.38464355468751");
relation
	["building"]
	(poly:"-7.3597429198273145 112.38464355468751 -7.561269314400291 112.39288330078126 -7.5803277913301415 112.62084960937501 -7.29981189306648 112.59613037109376 -7.3597429198273145 112.38464355468751"););
(._;>;);out body;
```

The result will be in json format and will be used in insight function, visit http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example to know more about overpass api. 

### 2. Shapefile Provider
