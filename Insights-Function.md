Insights function is a specific function that handled data that will be shown. During the Campaign creation process, Insight Functions are selected and configured to the needs of the Campaign. An example of an insight may be: "How many buildings have been mapped during the campaign?". The Insights Functions should be configurable so in our example, the underlying Insights Function might be: "Count features mapped" and the parameters may be "building".

### Creating it's UI
Insight function is just a class that processing data from Data Provider and show it when it's needed. For showing it, we need html template that can be shown on campaign dashboard.
To do it:
1. Go to [template folder](https://github.com/hotosm/field-campaigner/tree/develop/flask_project/campaign_manager/templates/campaign_widget/ui)
2. Create new html that will render whatever we one. 
3. For example for [showing completeness of osm features ](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/templates/campaign_widget/ui/feature_completeness.html)
4. Use data to be used for rendering. Data is automatically received from insight function. (Details is in next point)
5. Next one is creating insights function.

### Creating insight function
1. Go to insights_functions folder in [here](https://github.com/hotosm/field-campaigner/tree/develop/flask_project/campaign_manager/insights_functions)
2. Create a class with `AbstractInsightsFunction` as parent. Example is in [here](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/upload_coverage.py)
3. Code all non-implemented-functions. They are:
   - get_ui_html_file() : it will be needed for decided what html for UI should be use. Don't include extension on the name. Return name of desired template.
   - get_summary_html_file() : to be implemented
   - get_details_html_file() : to be implemented
   - get_data_from_provider() : it is needed for getting raw data from data provider. In here, data provider is used and get data from that. It is still raw, and processed in
   - process_data(raw_datas) : This function is needed for processing raw data to desired data and feeding to it's UI. So, formatting data is important in here so it matchs with format in UI.
4. Overide some functions. There are some important functions that can be overide:
   - post_process_data(data) : it is the next step after process_data() function. It could be used for process data in the next level.
   - initiate() : this function is called when initiation of class.
5. Then, import new class for in [__init__.py](https://github.com/hotosm/field-campaigner/blob/develop/flask_project/campaign_manager/insights_functions/__init__.py) so it could be shown when selecting insights function in creating/editing campaign.