# PPM Agile SDK - Java API by Example

This section describes PPM Agile SDK Java API through the example of the [Sample Connector](https://github.com/HPSoftware/ppm-agileSDK-home/tree/master/Sample_Connector/src).


## Integration Connector

The main class of the integration bundle must implement abstract class `com.ppm.integration.agilesdk.IntegrationConnector`, which defines the entry point of the PPM Agile SDK Connectors.

Let's looks at some of the key methods of [`IntegrationConnector`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/IntegrationConnector.html)

- `getExternalApplicationName()` &amp; `getExternalApplicationVersionIndication()`
The two methods define the name and (indicative) version of the external application that this connector can connect to. The name followed by the version number will identify the connector in the PPM integration configuration page.

- `getTargetApplicationIcon()`
This method defines the icon image of the external application. The return string should be in the form of a valid HTTP URL or data URI. This icon will be displayed in related web pages in PPM Center for better user experience. The supported image formats are PNG, JPEG and GIF. Recommend dimension of the image is 16px x 16px. [Data URI](http://en.wikipedia.org/wiki/Data_URI_scheme) scheme is a URI scheme that provides a way to include in-line data in web pages as if they were external resources.

- `getConnectorVersion()`
This method represents the version of your connector. It is not related with the version of the external application or the version of PPM. This number is also displayed on the PPM integrations configuration page.

- `getDriverConfigurationFields()`
This method defines the user-input fields for creating or updating integration instances. In the sample connector described below, some we do include some UI Widgets for demo purpose, even if they are not really used by the work plan or timesheet connectors (see the [UI Widgets section](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets) for more info).

- `getIntegrations()`
This method defines the implementations of integration points and returns one clas by integration use case.  So far, PPM provides two integration use cases. One is work plan, and the other is time sheet. This method should only return classes for teh feature that your connector supports. You do not need to implement both work plan and timesheet integrations, supporting only one use case is fine.


_File: SampleIntegrationConnector.java_

```
public class SampleIntegrationConnector extends IntegrationConnector {

    @Override
    public String getExternalApplicationName(){
        return "Sample Connector for imaginary external application";
    }

    @Override
    public String getExternalApplicationVersionIndication(){
        return "4.2";
    }

    @Override
    public String getConnectorVersion(){
        return "1.0";
    }

    @Override
    public String getTargetApplicationIcon(){
        return "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAApBJREFUeNqkUs9PE0EUftPdttvttqVVW6gEf4ClBpuKGmM8EI1GOTQSPfoXGOViohdvJt5JMHrxoIkXbwRU8GgkGMPBiJVGKEqElgplodt2d9vu7K4z25baM5N8+97Oe983b948ZJom7Gex1if2DgDZAGwM+UOdgFCCOOcJuht5GYJ5ME2SaP4FQyfGAJxM1AX+W8O8i7137nR3f6T3YEhwO920wHK5Ki/9yl/6+j07oqjaM5L3oa2CJjng4x7dSsQGDd0QNnN52GzFvJFjAW/v0UDX1Myib7egQFOkIWB28RwzOjJ8crAolQRJKsL7p7G20h6OpSErOoRrl/sGp6Z/jKoVfYFs52xW1NAT8VNd/cViSZBlBWhjx1+nLMzM5qyU6BEH0FhVVYVIb6CfcvYqMHV8IdwphKRCce/EyU+yRRiKixDkNyC9UoBUSgKGZcDn84coh6S9qF/BwN2MDXhd1wFjHaRiGRS1AmejHNy+7ofUqgITHxWwsU6gj65pmKecVg8MjDDGSK1ikEoVMAwEiGHh8Z0eK/zk1SawTmGvOgOxiHJaAjrOiDuqItcYgXG4gWkk3njwx7IO3t/WUK1SUyiH+o0m4vn1NXGL473g4DwWEBmsuZdnLFC/uU9REEt5ymkJ6HhyfXk1TWqT7ZwX7E4PsA6+Na7Ep3sUWAN5ez2zTDmtK5hGrqYq48nZWd/A0NWYy9PhZjkBroz+tsKeQ8ctq0i78tKXuSSuKONk7HPtk2ga00o+i769fXM/HI2fCPYNHPAFI646cUfdWlkUN34upLVadQxx3mlodArRoWEOPyfX0MBUC2BW5DAZjJskdpGgpyG/RvCZPM0E4twbyNVB+HbQs3frAvtZ/wQYAIlLIa+ciRrSAAAAAElFTkSuQmCC";
    }
    
    @Override
    public List<Field> getDriverConfigurationFields() {
        SelectList list = new SelectList(SampleConstants.APP_CLIENT_TYPE,"CLIENT_TYPE","3002",true);
        list.addLevel(SampleConstants.APP_CLIENT_TYPE, "CLIENT_TYPE");
        list.addOption(new SelectList.Option("3000","Manager"));
        list.addOption(new SelectList.Option("3001","employee"));
        list.addOption(new SelectList.Option("3002","big boss"));

        return Arrays.asList(new Field[]{
                new PlainText(SampleConstants.APP_CLIENT_ID, "CLIENT_ID", "","", true),
                new PasswordText(SampleConstants.APP_CLIENT_SECRET, "CLIENT_SECRET", "", "", true),
                new LineBreaker(),
                list,
                new LineBreaker(),
                new PlainText(SampleConstants.KEY_BASE_URL, "BASE_URL", "https://agilemanager-int.saas.hp.com", "",true),
                new LineBreaker(),
                new PlainText(SampleConstants.KEY_PROXY_HOST,"PROXY_HOST","","",false),
                new PlainText(SampleConstants.KEY_PROXY_PORT,"PROXY_PORT","","",false),
                new CheckBox(SampleConstants.KEY_USE_GLOBAL_PROXY,"USE_GLOBAL_PROXY","",false),
                new LineBreaker(),
            });
    }

    @Override
    public List<FunctionIntegration> getIntegrations() {
        return Arrays.asList(new FunctionIntegration[]{
            new SampleWorkPlanIntegration(),
            new SampleTimeSheetIntegration()
        });
    }
}
```

All the fields&#39; values may be shown on a page, as shown in the following picture (in page of [web-root\integrationcenter\index.jsp on tab of Hybrid Project]).

_Figure 3 - Sample integration configuration page with the methods function_
![Sample integration configuration page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_8_sample_integration_configuration_page.png)

**NOTE**
It is easier to create a new connector based on the source code of the Sample connector.  

## Data model classes

Data model classes are used to exchange data with PPM in the Agile SDK. They contain classes that represent tasks, actuals, work plan (for work plan integration) and work items as well as their timesheet line actual effort info (for timesheet integration).

The following tables describe what each data model class represents.

_Table 1 - Data model classes for Work Plan integration_

| Data model class | Description |
| --- | --- |
| [`ExternalWorkPlan`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalWorkPlan.html) | - `ExternalWorkPlan` represents a single Work Plan in PPM.<br>- It will be used as returned result in method [`#getExternalWorkPlan(WorkPlanIntegrationContext context, ValueSet values)`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/WorkPlanIntegration.html#getExternalWorkPlan-com.ppm.integration.agilesdk.pm.WorkPlanIntegrationContext-com.ppm.integration.agilesdk.ValueSet-)  in integration interface `WorkPlanIntegration`. |
| [`ExternalTask`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTask.html) | - `ExternalTask` represents a Task in PPM, with all the schedule &amp; task information. It doesn't include actual information directly.<br>It will be used as returned result in method `#getRootTasks()` in class [`ExternalWorkPlan`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalWorkPlan.html). |
| [`ExternalTaskActuals`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTaskActuals.html) | - `ExternalTaskActuals` represents a Task actuals information in PPM. It is always part of a `ExternalTask`.<br>It will be used as returned result in method `#getActuals()` of data model class [`ExternalTask`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTask.html). |

_Table 2 - Data model classes for Timesheet integration_

| Data model class | Description |
| --- | --- |
| [`ExternalWorkItem`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItem.html) | This class represents one timesheet line information. |
| [`ExternalWorkItemEffortBreakdown`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItemEffortBreakdown.html) | This class represents the daily effort (in hours) for one timesheet line.<br> It is returned by the method `#getEffortBreakDown()` of [`ExternalWorkItem`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItem.html). |



## Work plan integration classes

### WorkPlanIntegration

The abstract class `com.ppm.integration.agilesdk.pm.WorkPlanIntegration` provides extension on  **PPM work plan** , which can synchronize tasks from external applications, such as  **ALM Octane**, **CA Agile Central (Rally)**  or  **VersionOne**.

Let's look at the key methods of class [`WorkPlanIntegration`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/WorkPlanIntegration.html)

- `getMappingConfigurationFields()`
This method defines the user-input fields for task mapping page. (See the [UI Widgets section](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets)). All the fields will show on Figure 3 (for example username, password and so on).

- `linkTaskWithExternal()`
This method is a callback method when the mapping relationship between the PPM linked task and the external application is established. It will execute when the Submit button is clicked.

- `unlinkTaskWithExternal()`
This method is a callback method when the mapping relationship between the PPM linked task and the external application is deleted. It will execute then the "unlink" link is clicked and confirmed.

- `getExternalWorkPlan()`
This method should implement the logic that will retrieve data from the external application. It will be called when the background service "External Work Plan Sync" is run to synchronize tasks from 3rd-party tools, or when the icon of the linked task is clicked in the PPM "Quick View" work plan. 
	- The returned `ExternalWorkPlan` is declared as a task tree with multiple root tasks `ExternalTask` objects. This tree will be appended as sub-tree to the mapped task in PPM Center. Meanwhile, `ExternalTaskActuals` is used in `ExternalTask` to act as a data object that stores task actuals.
	- All property methods of `ExternalTask` are mapped to the PPM task attributes and actuals.

- `getCustomDetailPage()`
This method defines the URL of customized page, which will be displayed in the "Hybrid Project" tab on the Task Details page of the mapped task. Any JSP or HTML page in the standard PPM instance or customized page can be referenced by this method.

_File: `SampleWorkPlanIntegration.java`_

```
public class SampleWorkPlanIntegration extends WorkPlanIntegration{


    ........
    
	
    @Override
    public List<Field> getMappingConfigurationFields(WorkPlanIntegrationContext context,ValueSet values) {
        String strTemp="yyyy-MM-dd HH:mm:ss";
        try {
            java.util.Date endd = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").parse("2009-10-10 00:00:00");

            return Arrays.asList(new Field[]{
                new PlainText(SampleConstants.KEY_USERNAME,"USERNAME","","block",true),
                new PasswordText(SampleConstants.KEY_PASSWORD,"PASSWORD","","block",true),
                new LineBreaker(),
                new SampleEntityDropdown(SampleConstants.KEY_RELEASE,"RELEASE","block",true){

                    @Override
                    public List<String> getStyleDependencies() {
                        return Arrays.asList(new String[] { SampleConstants.KEY_CREATE_RELEASE });
                    }

                    @Override
                    public FieldAppearance getFieldAppearance(ValueSet values) {
                        return getCreateReleaseUselessFieldsAppearance(values);
                    }


                    @Override
                    public List<String> getDependencies(){
                        return Arrays.asList(new String[]{
                                SampleConstants.KEY_USERNAME,
                                SampleConstants.KEY_PASSWORD,
                        });
                    }

                    @Override
                    public List<Option> fetchDynamicalOptions(ValueSet values) {

                        if(!values.isAllSet(SampleConstants.KEY_BASE_URL)){
                            return null;
                        }
                        List<Option> options = new ArrayList<Option>(5);
                        options.add(new Option("releaseSample 1","Release Sample 922"));
                        options.add(new Option("releaseSample 2","Release Sample 932"));
                        options.add(new Option("releaseSample 3","Release Sample 940"));
                        options.add(new Option("releaseSample 4","Release Sample 941"));

                        return options;
                    }
                },
                new LineBreaker(),
                new LineBreaker(),
                new LineHr(),
                new LabelText("", "NEW_RELEASE_INFORMATION","block",false),
                new LineBreaker(),
                new CheckBox(SampleConstants.KEY_CREATE_RELEASE,"IS_CREATE_RELEASE","block",false),
                new LineBreaker(),
                new PlainText(SampleConstants.KEY_NAME,"CREATE_RELEASE_NAME","","block",false)
                {
                        @Override
                        public List<String> getStyleDependencies() {
                            return Arrays.asList(new String[] { SampleConstants.KEY_CREATE_RELEASE });
                        }

                        @Override
                        public FieldAppearance getFieldAppearance(ValueSet values) {
                            return getCreateReleaseFieldsAppearance(values);
                        }

                },
                new DatePicker(SampleConstants.KEY_START_TIME,"CREATE_RELEASE_START_TIME",new SimpleDateFormat(strTemp).format(endd),"block",false)
                {
                    @Override
                    public List<String> getStyleDependencies() {
                        return Arrays.asList(new String[] { SampleConstants.KEY_CREATE_RELEASE });
                    }

                    @Override
                    public FieldAppearance getFieldAppearance(ValueSet values) {
                        return getCreateReleaseFieldsAppearance(values);

                    }
                },
                new LineBreaker(),
                new NumberText(SampleConstants.KEY_SPRINT_DURATION,"CREATE_RELEASE_SPRINT_DURATION","","block",false)
                {
                    @Override
                    public List<String> getStyleDependencies() {
                        return Arrays.asList(new String[] { SampleConstants.KEY_CREATE_RELEASE });
                    }

                    @Override
                    public FieldAppearance getFieldAppearance(ValueSet values) {
                        return getCreateReleaseFieldsAppearance(values);

                    }
                },


            });
        } catch (ParseException e) {
            throw new RuntimeException("Error while parsing date", e);
        }
    }



    @Override
    public ExternalWorkPlan getExternalWorkPlan(WorkPlanIntegrationContext context,ValueSet values) {

        SampleTaskData smpData=new SampleTaskData();
        Date start_date=new Date(116,9,01);
        Date end_date=new Date(116,9,06);
        smpData.AddDataToFieldDict("start-date",start_date.toString());
        smpData.AddDataToFieldDict("end-date",end_date.toString());
        smpData.AddDataToFieldDict("name","Sample Task " + 3001);
        smpData.AddDataToFieldDict("id","3001");
        smpData.AddDataToFieldDict("owner-role","Dev");
        smpData.AddDataToFieldDict("owner-id","600127");
        ExternalTask.TaskStatus statue= ExternalTask.TaskStatus.IN_PLANNING;
        final SampleExternalTask workPlan=new SampleExternalTask(smpData, statue);

        SampleTaskData smpData2=new SampleTaskData();
        ExternalTask.TaskStatus statue2= ExternalTask.TaskStatus.IN_PLANNING;
        Date start_date2=new Date(116,10,01);
        Date end_date2=new Date(116,10,06);
        smpData2.AddDataToFieldDict("start-date",start_date2.toString());
        smpData2.AddDataToFieldDict("end-date",end_date2.toString());
        smpData2.AddDataToFieldDict("name","Sample Task " + 3001);
        smpData2.AddDataToFieldDict("id","3001");
        smpData2.AddDataToFieldDict("owner-role","Dev");
        smpData2.AddDataToFieldDict("owner-id","600127");
        smpData2.AddDataToFieldDict("name","Sample Task " + 3002);
        final SampleExternalTask workPlan2=new SampleExternalTask(smpData2,statue2);

        return new ExternalWorkPlan(){

            @Override
            public List<ExternalTask> getRootTasks() {
                return Arrays.asList(new ExternalTask[]{
                        workPlan,
                        workPlan2
                });
            }

        };

    }
}
```

_Figure 4 - Sample code (`getMappingConfigurationFields()`) is called in project task mapping page_
![Sample code in project task mapping page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_9_sample_code_in_work_plan_mapping_page.png)

The following picture is the last step when mapping PPM task with agile tool. It will show custom page that returns as a result of function getCustomDetailPage. The page will show at the green frame part in Figure 5.

_Figure 5 - Sample code (`getCustomDetailPage()`) is called in this page_
![Sample code in work plan task hybrid tab](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_10_sample_code_getCustomDetailsPage_called_in_page.png)

**NOTE**

_The following two lines can be inserted into custom jsp pages to retrieve run-time context and parameters._

```
<%@ include file="/integrationcenter/sdk/include-workplan-integration.jsp" %>
<%
    ValueSet values = (ValueSet) request.getAttribute(JspConstants.WORKPLAN_INTEGRATION_VALUE_SET);
    WorkPlanIntegrationContext context = (WorkPlanIntegrationContext) request.getAttribute(JspConstants.WORKPLAN_INTEGRATION_CONTEXT);
%>
```

_Figure 6 - Sample code (`getExternalWorkPlan()`) is called when clicking on the agile tool icon or when the "External Work Plan Sync" Service runs.
![Sample code to retrieve tasks from an external application](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_11_getExternalWorkplan_called_in_background.png)


## Timesheet integration classes

### TimeSheetIntegration

Abstract class `com.ppm.integration.agilesdk.tm.TimeSheetIntegration` provides extension on  **PPM time sheet** , which can get time sheet line data (hours spent each day on work items) from external applications.

Let's look at the key methods of class [`TimeSheetIntegration`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/TimeSheetIntegration.html)

-  `getMappingConfigurationFields()`
It is a method that defines the user-input fields for task mapping page. (See the [UI Widgets section](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets)).

-  `getExternalWorkItems()`
It is a callback method invoked when retrieving external items for PPM timesheet.
In this method, you can define your own logic to get `ExternalWorkItem` objects that will be added to the PPM timesheet. The returned result of this method is shown in Figure 7.
	- Each returned `ExternalWorkItem` contains information for an external work item, i.e. a timesheet line. It should be implemented by connector developers. 
	- All property methods of `ExternalWorkItem` will be mapped to the PPM timesheet line attributes and time info.

_File: `SampleTimeSheetIntegration.java`_

```
public class SampleTimeSheetIntegration extends TimeSheetIntegration {
    
	@Override
    public List<Field> getMappingConfigurationFields(ValueSet paramValueSet){
        return Arrays.asList(new Field[]{
                new PlainText(SampleConstants.KEY_USERNAME,"USERNAME","admin",true),
                new PasswordText(SampleConstants.KEY_PASSWORD,"PASSWORD","admin",true)
        });
    }
    private static final DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");

    @Override
    public List<ExternalWorkItem> getExternalWorkItems(TimeSheetIntegrationContext context, final ValueSet values) {

        final List<ExternalWorkItem> items = getExternalWorkItemsByTasks(context, values);

        return items;
    }

    public List<ExternalWorkItem> getExternalWorkItemsByTasks(TimeSheetIntegrationContext context, final ValueSet values)
    {
        final List<ExternalWorkItem> items = Collections.synchronizedList(
            new LinkedList<ExternalWorkItem>());
        Date startDate=new Date(114,02,01);
        Date finishDate=new Date(114,02,15);

        items.add(new SampleExternalWorkItem("Meetings",45," Release error",startDate,finishDate));
        items.add(new SampleExternalWorkItem("other",15,"TimeSheet error",startDate,finishDate));
        return items;
    }


    private class SampleExternalWorkItem extends ExternalWorkItem {

        String name="";
        long totalEffort = 0;
        String errorMessage = null;
        Date startDate;
        Date finishDate;
        Map<String, Long> effortList = new HashMap<>();

        public SampleExternalWorkItem(String Name,long TotalEffort,
                String ErrorMessage,Date startDate,Date finishDate) {
            this.name=Name;
            this.totalEffort=TotalEffort;
            this.errorMessage=ErrorMessage;
            this.startDate = startDate;
            this.finishDate = finishDate;
        }

        @Override
        public String getName() {
            return this.name;
        }

        @Override
        public Double getTotalEffort() {
            return (double)totalEffort;
        }

        @Override
        public ExternalWorkItemEffortBreakdown getEffortBreakDown() {

            ExternalWorkItemEffortBreakdown effortBreakDown = new ExternalWorkItemEffortBreakdown();

            int numOfWorkDays = getDaysDiffNumber(startDate,finishDate);

            if (numOfWorkDays > 0) {
                Calendar calendar = new GregorianCalendar();
                calendar.setTime(startDate);

                for(int i = 0; i < numOfWorkDays; i++) {
                    Long effort = effortList.get(dateFormat.format(calendar.getTime()));
                    if(effort == null) effort = 0L;
                    effortBreakDown.addEffort(calendar.getTime(), (double)totalEffort/(double)numOfWorkDays);

                    // move to next day
                    calendar.add(Calendar.DAY_OF_MONTH, 1);
                }
            }

            return effortBreakDown;
        }

        @Override
        public String getErrorMessage() {
            return errorMessage;
        }
        public int getDaysDiffNumber(Date startDate, Date endDate) {
            Calendar start = new GregorianCalendar();
            start.setTime(startDate);

            Calendar end = new GregorianCalendar();
            end.setTime(endDate);
            //move to last millsecond
            end.set(Calendar.HOUR_OF_DAY,23);
            end.set(Calendar.MINUTE,59);
            end.set(Calendar.SECOND,59);
            end.set(Calendar.MILLISECOND,999);

            Calendar dayDiff =  Calendar.getInstance();
            dayDiff.setTime(startDate);
            int diffNumber  = 0;
            while (dayDiff.before(end)) {
                diffNumber ++;
                dayDiff.add(Calendar.DAY_OF_MONTH, 1);
            }
            return diffNumber;
        }
    }
}
```

_Figure 7 - Sample code (`getExternalWorkItemsByTasks()`) is called in this Timesheet page_
![Sample code to retrieve external work items in timesheets](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_12_getExternalWorkItems_called_timesheet_page.png)

  
  
### ExternalWorkItemEffortBreakdown

`com.ppm.integration.agilesdk.tm.ExternalWorkItemEffortBreakdown` is a data class used for storing external work item&#39;s efforts. It contains actual daily effort, in hours, which are retrieved from the 3rd-party application. The class is used as the return type of method `ExternalWorkItem#getEffortBreakDown()`.

The full javadoc of class `ExternalWorkItemEffortBreakdown` is provided [here](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItemEffortBreakdown.html), but basically all you have to do in method `#getEffortBreakDown()` is instantiate a new `ExternalWorkItemEffortBreakdown` instance and fill it with daily hour info by calling `#addEffort(java.util.Date day, double effort)` or `#addEffort(java.lang.String date, double effort)` (this method takes date in format "YYYY-MM-DD").


[\[_Next: UI Widgets_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets) 