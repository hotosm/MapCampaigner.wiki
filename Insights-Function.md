Insights function is a specific function that handled data that will be shown. During the Campaign creation process, Insight Functions are selected and configured to the needs of the Campaign. An example of an insight may be: "How many buildings have been mapped during the campaign?". The Insights Functions should be configurable so in our example, the underlying Insights Function might be: "Count features mapped" and the parameters may be "building".

## Insight Functions
There are insights functions that provided for now.

### 1. Count Feature
This insight function has purpose for showing pie chart and counting by feature type. For example, for building, it will count how many feature by it's type (hospital, school, etc)

### 2. Feature Attribute Completeness
This function will show in percentage, showing what feature that has attributes that defined in form. On the form, fill attribute input with desired attributes that need to be looked.
For example:
- `name=` : it will check all of feature that has name in it, and count how many has name and how many doesn't. 
- `name=Center` : it will check all of feature that has name in it, and count how many has name is 'Center' and how many doesn't. 
- `name=Center;building=hospital` : it will check all of feature that has name and building in it, and count how many has name is Center and building is hospital and how many doesn't. 
This function will show in percentage of how many feature that fullfill the attributes and how many doesn't. And it also shows details of these features in table that directed to osm.

### 3. Upload Coverage
This function is handling coverage for campaing. It will ask for uploading coverage in shapefile and also showing it on dashboard. 

### 4. OSMCHA error
This function is showing changeset error from osmcha within geometry of campaing. But because osmcha needs bbox instead polygon, some of data can be out of campaign.

## Creating insight function
Creating insight function is not hard, but a little bit tricky because format data from insights function should be same with it's template. The step for creating one is create it's UI, and then create it's function class. But we could use existing UI for it.

### Creating it's UI
Insight function is just a class that processing data from Data Provider and show it when it's needed. For showing it, we need html template that can be shown on campaign dashboard.
To do it:
1. Go to [template folder](https://github.com/hotosm/field-campaigner/tree/develop/flask_project/campaign_manager/templates/campaign_widget/ui)
2. Create new html that will render whatever we want. 
3. For example for [showing completeness of osm features ](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/templates/campaign_widget/ui/feature_completeness.html)
4. Use data to be used for rendering. Data is automatically received from insight function. (Details is in next point)
5. Next one is creating insights function.

### Creating insight function
There are some important one for insights function.
1. Implemented non-implemented-functions from `AbstractInsightsFunction` parent. They are :
   - get_ui_html_file(self)
   - get_summary_html_file(self)
   - get_details_html_file(self)
   - get_data_from_provider(self)
   - process_data(raw_data)
2. There are some attributes that needed, which are:
   - function_name : for showing to front end what humanist name for the function.
   - category : for define what category is this function. There are 4 category, ['coverage', 'quality', 'error', 'engagement']. Assign this attribute with list, and can be multiple category.
   - need_feature : it is needed for telling form is this functions needs feature or not. Feature in here is for passing to osm, what feature do we use.
   - need_required_attributes : it is needed for telling form is this functions needs attributes or not. Attributes in here is needed for processing data, that can be used as filtering.
   - icon : is used for telling frontend what awasome-font class that will be used.

After know the important one, let's look on how to create it.
1. Go to insights_functions folder in [here](https://github.com/hotosm/field-campaigner/tree/develop/flask_project/campaign_manager/insights_functions)
2. Create a class with `AbstractInsightsFunction` as parent. Example is in [here](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/upload_coverage.py)
3. Code all non-implemented-functions. They are:
    - get_ui_html_file(self) : it will be needed for decided what html for UI should be use. Don't include extension on the name. Return name of desired template.
   - get_summary_html_file(self) : _to be implemented_
   - get_details_html_file(self) : _to be implemented_
   - get_data_from_provider(self) : it is needed for getting raw data from data provider. In here, data provider is used and get data from that. It is still raw, and processed in
   - process_data(self, raw_data) : This function is needed for processing raw data to desired data and feeding to it's UI. So, formatting data is important in here so it match with format in UI.
4. Override some functions. There are some interesting functions that can be override:
   - post_process_data(self, data) : it is the next step after process_data() function. It could be used for process data in the next level.
   - initiate(self) : this function is called when initiation of class.
5. Then, import new class for in [__init__.py](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/__init__.py) so it could be shown when selecting insights function in creating/editing campaign.

### Example Implementation
We will look on `feature attributes completeness` insight function.
here is the [class](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/feature_attribute_completeness.py)
It has parent [AbstractOverpassInsightFunction](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py). it's parent is inherit `AbstractInsightsFunction`. second level parent is needed because of multiple use for insight function that needs data from data provider osm. But please look at the functions in these class (those are non-implemented-function)

Here is the UI function : [get_ui_html_file(self)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/feature_attribute_completeness.py#L16). The templates can be looked in [here](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/templates/campaign_widget/ui/feature_completeness.html)

Here is [get_data_from_provider(self)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py#L18) function. Because the purpose of this is from osm, so it uses overpass provider.

Here is [process_data(self, raw_datas)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py#L27) function that process raw data from data provider.

And finally, here the [post_process_data(self, data)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py#L27) function that will be used for formatting data to UI. We could see on templates and the data formatting in here is should be same.