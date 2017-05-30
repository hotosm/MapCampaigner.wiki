These Data Providers have been implemented so far.

### 1. Overpass Provider

Here is the [module](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/data_providers/overpass_provider.py)

This data provider access data from Overpass, to query the Overpass API the following parameters are used: 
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

The result will be in JSON format and will be used in insight function, visit http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example to know more about Overpass API. 

### 2. Shapefile Provider

Here is the [module](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/data_providers/shapefile_provider.py)

Shapefile provider is used for getting shapefile by absolute path, getting its file and converting to geoJSON. This provider is used currently being used by the campaign-coverage insights function.