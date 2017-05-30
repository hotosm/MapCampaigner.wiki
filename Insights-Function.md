Insights function is a specific function that handled data that will be shown. During the Campaign creation process, Insight Functions are selected and configured to the needs of the Campaign. An example of an insight may be: "How many buildings have been mapped during the campaign?". The Insights Functions should be configurable so in our example, the underlying Insights Function might be: "Count features mapped" and the parameters may be "building".

### Creating it's UI
Insight function is just a class that processing data from Data Provider and show it when it's needed. For showing it, we need html template that can be shown on campaign dashboard.
To do it:
1. Go to [template folder](https://github.com/hotosm/field-campaigner/tree/develop/flask_project/campaign_manager/templates/campaign_widget/ui)
2. Create new html that will render whatever we want. 
3. For example for [showing completeness of osm features ](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/templates/campaign_widget/ui/feature_completeness.html)
4. Use data to be used for rendering. Data is automatically received from insight function. (Details is in next point)
5. Next one is creating insights function.

### Creating insight function
1. Go to insights_functions folder in [here](https://github.com/hotosm/field-campaigner/tree/develop/flask_project/campaign_manager/insights_functions)
2. Create a class with `AbstractInsightsFunction` as parent. Example is in [here](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/upload_coverage.py)
3. Code all non-implemented-functions. They are:
   - get_ui_html_file() : it will be needed for decided what html for UI should be use. Don't include extension on the name. Return name of desired template.
   - get_summary_html_file() : _to be implemented_
   - get_details_html_file() : _to be implemented_
   - get_data_from_provider() : it is needed for getting raw data from data provider. In here, data provider is used and get data from that. It is still raw, and processed in
   - process_data(raw_datas) : This function is needed for processing raw data to desired data and feeding to it's UI. So, formatting data is important in here so it match with format in UI.
4. Override some functions. There are some interesting functions that can be override:
   - post_process_data(data) : it is the next step after process_data() function. It could be used for process data in the next level.
   - initiate() : this function is called when initiation of class.
5. Then, import new class for in [__init__.py](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/__init__.py) so it could be shown when selecting insights function in creating/editing campaign.

### Example Implementation
We will look on `feature attributes completeness` insight function.
here is the [class](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/feature_attribute_completeness.py)
It has parent `[AbstractOverpassInsightFunction](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py)`. it's parent is inherit `AbstractInsightsFunction`. second level parent is needed because of multiple use for insight function that needs data from data provider osm. But please look at the functions in these class (those are non-implemented-function)

Here is the UI function : [get_ui_html_file(self)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/feature_attribute_completeness.py#L16). The templates can be looked in [her[here](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/templates/campaign_widget/ui/feature_completeness.html)

Here is [get_data_from_provider(self)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py#L18) function. Because the purpose of this is from osm, so it uses overpass provider.

Here is [process_data(self, raw_datas)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py#L27) function that process raw data from data provider.

And finally, here the [post_process_data(self, data)](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/_abstract_overpass_insight_function.py#L27) function that will be used for formatting data to UI. We could see on templates and the data formatting in here is should be same.