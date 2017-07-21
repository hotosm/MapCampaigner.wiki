# Data Management
Field campaigner is not using database for it's data, instead using file to save data. All of data is saved in three different folder, which are:
- campaign : it will contains campaign that created in field campaigner website.
- coverage : it will contains AOI of campaign in geojson format that generated from field campaigner website.
- surveys : it will contains surveys that used for default setup of type when create/edit campaign.
These three folder is needed and make sure these are under same folder.

# Deployment Setup
Field campaigner can use any folder for it's data, unless those folders above are presented. But officially, we have repo that can used by others. 
Here is the repo:
```
https://github.com/hotosm/field-campaigner-data
```
For setup, check in [here](https://github.com/hotosm/field-campaigner/wiki/Deployment#install-docker)

# Campaign File
Campaign is used for save our campaign. The filename is uuid of campaign. It is automatically generated when create campaign, or can create file manually.

Here is the format:
```json
{
    "campaign_creator": "creator",
    "campaign_managers":["manager1","manager2"],
    "campaign_status":"Start",
    "coverage":{
        "last_uploader":"uploader",
        "last_uploaded":"last date of uploaded",
        "geojson":"Geojson of coverage."
    }
    "dashboard_settings":"Dashboard setting that want to be used",
    "description":"Description of campaign",
    "edited_at":"Date of last edited",
    "edited_by":"Edited by",
    "end_date":"End of date of campaign",
    "geometry":"AOI of campaign in geojson",
    "map_type":"type of may that want to used on detail",
    "name":"Name of campaign",
    "remote_projects":[],
    "selected_functions":{
        "function-1":{
            "function":"CountFeature",
            "category":"quality-function",
            "feature":"amenity=cafe",
            "attributes":"",
            "type":"Cafe"
        },
        "function-2":{
            "function":"FeatureAttributeCompleteness",
            "category":"quality-function",
            "feature":"amenity=cafe",
            "attributes":"",
            "type":"Cafe"
        },
        "function-3":{
            "function":"UploadCoverage",
            "category":"coverage-function",
            "feature":"",
            "attributes":"",
            "type":""
        },
        "function-4":{
            "function":"OsmchaChangesets",
            "category":"error-function",
            "feature":"",
            "attributes":"",
            "type":""
        },
        "function-5":{
            "function":"OsmchaFeatures",
            "category":"error-function",
            "feature":"",
            "attributes":"",
            "type":""
        },
        "function-6":{
            "function":"MapperEngagement",
            "category":"engagement-function",
            "feature":"amenity=cafe",
            "attributes":"",
            "type":"Cafe"
        }
    },
    "start_date":"Start date of campaign",
    "types":{
        "type-1":{
            "type":"Cafe",
            "tags":[]
        }
    },
    "uploader":"uploader",
    "uuid":"should be save with filename",
    "version":3
}
```
# Coverage File
Coverage file is just list of geojson of coverage for campaign. The name of file need to be same with uuid of campaign.

# Survey File
Survey file is used for giving user option for default type of campaign that need to be checked. The file is in yaml.
<in editing>
