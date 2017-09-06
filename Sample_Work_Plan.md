## Work plan Integration

The work plan integration allows to expose some of the Agile entities (Stories, Epics, Sprints, etc.) as read-only tasks in the PPM Project work plan.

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

    _File: [`SampleWorkPlanIntegration.java`](https://github.com/HPSoftware/ppm-agileSDK-home/blob/master/sample-connector/src/com/ppm/integration/agilesdk/connector/sample/SampleWorkPlanIntegration.java)_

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

### Data model classes

Data model classes are used to exchange data with PPM in the Agile SDK. They contain classes that represent tasks, actuals, work plan.

The following tables describe what each data model class represents.

_Table 1 - Data model classes for Work Plan integration_

| Data model class | Description |
| --- | --- |
| [`ExternalWorkPlan`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalWorkPlan.html) | - `ExternalWorkPlan` represents a single Work Plan in PPM.<br>- It will be used as returned result in method [`#getExternalWorkPlan(WorkPlanIntegrationContext context, ValueSet values)`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/WorkPlanIntegration.html#getExternalWorkPlan-com.ppm.integration.agilesdk.pm.WorkPlanIntegrationContext-com.ppm.integration.agilesdk.ValueSet-)  in integration interface `WorkPlanIntegration`. |
| [`ExternalTask`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTask.html) | - `ExternalTask` represents a Task in PPM, with all the schedule &amp; task information. It doesn't include actual information directly.<br>It will be used as returned result in method `#getRootTasks()` in class [`ExternalWorkPlan`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalWorkPlan.html). |
| [`ExternalTaskActuals`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTaskActuals.html) | - `ExternalTaskActuals` represents a Task actuals information in PPM. It is always part of a `ExternalTask`.<br>It will be used as returned result in method `#getActuals()` of data model class [`ExternalTask`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTask.html). |

[\[_Next: Timesheet Integration_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Sample_Timesheet)