## PPM Agile SDK - Java API by Example

This section describes PPM Agile SDK Java API through the example of the [Sample Connector](https://github.com/HPSoftware/ppm-agileSDK-home/tree/master/Sample_Connector/src).

### Data model classes

Data model classes are used to exchange data with PPM in the Agile SDK. They contain classes that represent tasks, actuals, work plan (for work plan integration) and work items as well as their actual effort info (for timesheet integration).

The following table describes what each data model class represents.

_Table 2 - Data model classes for Work Plan integration_

| Data model class | Description |
| --- | --- |
| `<a href="https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalWorkPlan.html">ExternalWorkPlan</a>` | - `ExternalWorkPlan` represents a single Work Plan in PPM.<br>- It will be used as returned result in method `[#getExternalWorkPlan(WorkPlanIntegrationContext context, ValueSet values)](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/WorkPlanIntegration.html#getExternalWorkPlan-com.ppm.integration.agilesdk.pm.WorkPlanIntegrationContext-com.ppm.integration.agilesdk.ValueSet-)`  in integration interface `WorkPlanIntegration`. |
| `[ExternalTask](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTask.html)` | - `ExternalTask` represents a Task in PPM, with all the schedule &amp; task information. It doesn't include actual information directly.<br>It will be used as returned result in method `#getRootTasks()` in class `[ExternalWorkPlan](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalWorkPlan.html)`. |
| `[ExternalTaskAcuals](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTaskActuals.html)` | - `ExternalTaskActuals` represents a Task actuals information in PPM. It is always part of a `ExternalTask`.<br>It will be used as returned result in method `#getActuals()` of data model class `[ExternalTask](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/ExternalTask.html)`. |

_Table 3 - Data model classes for Timesheet integration_

| Data model class | Description |
| --- | --- |
| `[ExternalWorkItem](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItem.html)` | This class represents one timesheet line information. |
| `[ExternalWorkItemEffortBreakdown](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItemEffortBreakdown.html)` | This class represents the daily effort (in hours) for one timesheet line.<br> It is returned by the method `#getEffortBreakDown()` of `[ExternalWorkItem](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItem.html)`. |

  
#### ExternalWorkItemActualEfforts

`com.hp.ppm.integration.tm.ExternalWorkItemActualEfforts` provides data class of external work item&#39;s actual efforts. It contains actual daily effort, which can be got from the 3rd-party application. The class is used as content of external data which can be got through method `getExternalData()` in another `IExternalWorkItem` data.

_ExternalWorkItemActualEfforts class in `SampleTimeSheetIntegration.java`_

```
public class ExternalWorkItemActualEfforts {

	public static final String JSON_KEY_FOR_ACTUAL_EFFORT = "actualEffort";

	private static final String dateFormatStr = "yyyy-MM-dd";

	public static final DateFormat dateFormat = new SimpleDateFormat(dateFormatStr);

	public DateFormat getDateFormat() {
		return dateFormat;
	}

	private HashMap<String, Double> effortList = new HashMap<>();

	public HashMap<String, Double> getEffortList() {
		return effortList;
	}

	public JSONObject toJson() {
		List<Map.Entry<String, Double>> list = new ArrayList<Map.Entry<String, Double>>(effortList.entrySet());
		Collections.sort(list, new Comparator<Map.Entry<String, Double>>() {
		public int compare(Entry<String, Double> o1, Entry<String, Double> o2) {
		   return o1.getKey().compareTo(o2.getKey());
		   }
	   });

		JSONArray effortListArr = new JSONArray();
		for (Map.Entry<String, Double> entry : list) {
			JSONObject effortByDay = new JSONObject();
			effortByDay.put("date", entry.getKey());
			effortByDay.put("effort", entry.getValue());
			effortListArr.add(effortByDay);
		}

		JSONObject actualEffort = new JSONObject();
		actualEffort.put("dateFormat", dateFormatStr);
		actualEffort.put("effortList", effortListArr);
		return actualEffort;
	}
}
```


- `getDateFormat()`
This method defines the pre-defined DateFormat that will be used as DateFormat to parse the Json string.

- `getEffortList()`
This method will return work items&#39;s list of daily effort in the period of timesheet. Every item of the list will be stored as one item of the Map. The String is the date in the format returned by `getDateFormat()`, and the Double is the effort in hours. 

-  `toJson()`
This method transforms the private property effortList to JsonObject while the items in the JsonObject are sorted according to the date in descending order. Its format will be shown like the following example: {"dateFormat":"yyyy-MM-dd","effortList":[{"date":"2016-09-01","effort":1}, {"date":"2016-09-02","effort":2}, {"date":"2016-09-02","effort":2}]}]}.

**NOTE**

You must use "YYYY-MM-DD" as the DateFormat string.

### Integration interfaces

The main class of the integration bundle must implement integration interface `com.hp.ppm.integration.IntegrationConnector`, which defines the entry point of the integration bundle.

#### IntegrationConnector

(`com.hp.ppm.integration.IntegrationConnector`)

_File: `IntegrationConnector.java`_

```
public interface IntegrationConnector {

  String getTargetApplication();
  String getTargetApplicationVersion();
  String getTargetApplicationIcon();
  List<Field> getDriverConfigurationFields();
  List<FunctionIntegration> getIntegrations();
  IntegrationConnectorInstance getBuildinInstance();
}
```

- `getTargetApplication()` &amp; `getTargetApplicationVersion()`
The two methods define the name and version of the external application. The name followed by the version number is the text identifier of this bundle.

- `getTargetApplicationIcon()`
This method defines the icon image of the external application. The return string should be in the form of a valid HTTP URL or data URI. This icon will be displayed in related web pages in PPM Center for better user experience. The supported image formats are PNG, JPEG and GIF. Recommend dimension of the image is 16px x 16px. [Data URI](http://en.wikipedia.org/wiki/Data_URI_scheme) scheme is a URI scheme that provides a way to include in-line data in web pages as if they were external resources.

- `getDriverConfigurationFields()`
This method defines the user-input fields for creating or updating integration instances. In the sample shown above, some kinds of UI Widgets are used here (see the [UI Widgets section](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets)).

- `getIntegrations()`
This method defines the implementations of integration points.  So far, PPM provides two integration points interfaces. One is work plan, and the other is time sheet.

**NOTE**

Integration points are defined as sub-interfaces of the tagging Interface `com.hp.ppm.integration.FunctionIntegration`. They specify the interactions and exchange data format between PPM Center and external applications.

_File: SampleIntegrationConnector.java_

```
public class SampleIntegrationConnector implements IntegrationConnector {

	@Override
	public String getTargetApplication() {
			return "Sample Connector";
	}

	@Override
	public String getTargetApplicationVersion() {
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
		list.addOption(new Option("3000","Manager"));
		list.addOption(new Option("3001","employee"));
		list.addOption(new Option("3002","big boss"));
		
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

	@Override
	public IntegrationConnectorInstance getBuildinInstance() {
			return null;
	}
}
```

All the fields&#39; values may be shown on a page, as shown in the following picture (in page of [web-root\integrationcenter\index.jsp on tab of Hybrid Project]).

_Figure 8 - Sample integration configuration page with the methods function_
![Sample integration configuration page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_8_sample_integration_configuration_page.png)


#### WorkPlanIntegration

(`com.hp.ppm.integration.pm.WorkPlanIntegration`)

The interface `com.hp.ppm.intergration.pm.WorkPlanIntegration` provides extension on  **PPM work plan** , which can synchronize tasks from external applications, such as  **CA Agile Central (Rally)**  or  **VersionOne**. It is a kind of integration point, so it extends the tagging interface `FunctionIntegration`.

_File: `WorkPlanIntegration.java`_

```
public interface WorkPlanIntegration extends FunctionIntegration {
    List<Field> getMappingConfigurationFields(WorkPlanIntegrationContext context, ValueSet values);
    boolean linkTaskWithExternal(WorkPlanIntegrationContext context, ValueSet values);
    boolean unlinkTaskWithExternal(WorkPlanIntegrationContext context, ValueSet values);
    IExternalWorkPlan getExternalWorkPlan(WorkPlanIntegrationContext context, ValueSet values);
    String getCustomDetailPage();
}
```

- `getMappingConfigurationFields()`
This method defines the user-input fields for task mapping page. (See the [UI Widgets section](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets)). All the fields will show on Figure 9 (for example username, password and so on).

- `linkTaskWithExternal()`
This method is callback method when the mapping relationships between PPM Center tasks and the external application are established. It will execute when the Submit button is clicked.

- `unlinkTaskWithExternal()`
This method is callback method when the mapping relationships between PPM Center tasks and the external application are deleted.

- `getExternalWorkPlan()`
This method should implement how to retrieve data from the external application. It will be called when the background service "External Work Plan Sync" is run to synchronize tasks from 3rd-party tools.
	- The returned `IExternalWorkPlan` is declared as task tree with multiple root tasks `com.hp.ppm.integration.pm.IExternalTask`. And this tree will be appended as sub-tree onto the mapped task in PPM Center. Meanwhile, `com.hp.ppm.integration.pm.ITaskActual` is used in `IExternalTask` to act as a data interface that stores task actuals.
	- All property methods of `com.hp.ppm.integration.pm.IExternalTask` are mapped to the PPM Center task attributes and actuals.

- `getCustomDetailPage()`
This method defines the URL of customized page, which will be displayed in the "Hybrid Project" tab on the Task Details page of the mapped task. Any page in the standard PPM Center instance or customized page can be referenced by this method.

_File: `SampleWorkPlanIntegration.java`_

```
public class SampleWorkPlanIntegration implements WorkPlanIntegration {

	......

	@Override
	public List<Field> getMappingConfigurationFields(WorkPlanIntegrationContext context,ValueSet values) {
		String strTemp="yyyy-MM-dd HH:mm:ss";
		try {
				java.util.Date endd = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").parse("2009-10-10 00:00:00");
				return Arrays.asList(new Field[]{
					new PlainText(SampleConstants.KEY_USERNAME,"USERNAME","","block",true),
					new PasswordText(SampleConstants.KEY_PASSWORD,"PASSWORD","","block",true),
					new LineBreaker(),
					new SampleEntityDropdown(SampleConstants.KEY_RELEASE,"RELEASE","block",true){ ... },
					new LineBreaker(),
					new LineBreaker(),
					new LineHr(),
					new LableText("", "NEW_RELEASE_INFORMATION","block",false),
					new LineBreaker(),
					new CheckBox(SampleConstants.KEY_CREATE_RELEASE,"IS_CREATE_RELEASE","block",false),
					new LineBreaker(),
					new PlainText(SampleConstants.KEY_NAME,"CREATE_RELEASE_NAME","","block",false){ ...},
					new DatePicker(SampleConstants.KEY_START_TIME,"CREATE_RELEASE_START_TIME"
						,new SimpleDateFormat(strTemp).format(endd),"block",false),
					new LineBreaker(),
					new NumberText(SampleConstants.KEY_SPRINT_DURATION,"CREATE_RELEASE_SPRINT_DURATION",
							"","block",false),
					{ ... },
		});
	}

	@Override
	public boolean linkTaskWithExternal(WorkPlanIntegrationContext context,ValueSet values) {
		return false;
	}

	@Override
	public IExternalWorkPlan getExternalWorkPlan(WorkPlanIntegrationContext context,ValueSet values) {
		SampleTaskData smpData=new SampleTaskData();
		Date start_date=new Date(116,9,01);
		Date end_date=new Date(116,9,06);
		smpData.AddDataToFieldDict("start-date",start_date.toString());
		smpData.AddDataToFieldDict("end-date",end_date.toString());
		smpData.AddDataToFieldDict("name","Sample Task " + 3001);
		smpData.AddDataToFieldDict("id","3001");
		smpData.AddDataToFieldDict("owner-role","Dev");
		smpData.AddDataToFieldDict("owner-id","600127");
		TaskStatus statue=TaskStatus.IN_PLANNING;
		final SampleIExternalTask workPlan=new SampleIExternalTask(smpData,statue);
		SampleTaskData smpData2=new SampleTaskData();
		TaskStatus statue2=TaskStatus.IN_PLANNING;
		Date start_date2=new Date(116,10,01);
		Date end_date2=new Date(116,10,06);
		smpData2.AddDataToFieldDict("start-date",start_date2.toString());
		smpData2.AddDataToFieldDict("end-date",end_date2.toString());
		smpData2.AddDataToFieldDict("name","Sample Task " + 3001);
		smpData2.AddDataToFieldDict("id","3001");
		smpData2.AddDataToFieldDict("owner-role","Dev");
		smpData2.AddDataToFieldDict("owner-id","600127");
		smpData2.AddDataToFieldDict("name","Sample Task " + 3002);
		final SampleIExternalTask workPlan2 = new SampleIExternalTask(smpData2,statue2);
		
		return new IExternalWorkPlan(){
			@Override
			public List<IExternalTask> getRootTasks() {
				return Arrays.asList(new IExternalTask[]{workPlan, Plan2}
				);
			}
		};
	}

	@Override
	public boolean unlinkTaskWithExternal(WorkPlanIntegrationContext context,ValueSet values) {
		return false;
	}

	@Override
	public String getCustomDetailPage() {
		return null;
	}
}
```

_Figure 9 - Sample code (`getMappingConfigurationFields()`) is called in project task mapping page_
![Sample code in project task mapping page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_9_sample_code_in_work_plan_mapping_page.png)

The following picture is the last step when mapping PPM task with agile tool. It will show custom page that returns as a result of function getCustomDetailPage. The page will show at the green frame part in Figure 11.

_Figure 10 - Sample code (`getCustomDetailPage()`) is called in this page_
![Sample code in work plan task hybrid tab](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_10_sample_code_getCustomDetailsPage_called_in_page.png)

**NOTE**

_The following two lines can be inserted into custom jsp page to retrieve run-time context and parameters._

```
<%@ include file="/integrationcenter/sdk/include-workplan-integration.jsp" %>
<%
    ValueSet values = (ValueSet) request.getAttribute(JspConstants.WORKPLAN_INTEGRATION_VALUE_SET);
    WorkPlanIntegrationContext context = (WorkPlanIntegrationContext) request.getAttribute(JspConstants.WORKPLAN_INTEGRATION_CONTEXT);
%>
```

_Figure 11 - Sample code (`getExternalWorkPlan()`) is called in background_
![Sample code to retrieve tasks from external application](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_11_getExternalWorkplan_called_in_background.png)


#### WorkPlanIntegration2

(`com.hp.ppm.integration.pm.WorkPlanIntegration2`, introduced in PPM Center 940)

The interface `com.hp.ppm.intergration.pm.WorkPlanIntegration2` provides improvements on **PPM work plan** integration. It extends `WorkPlanIntegration` and overrides method `linkTaskWithExternal()`. This improvement allows a better control of how integration settings are generated.

_File: `WorkPlanIntegration2.java`_

```
public interface WorkPlanIntegration2 extends WorkPlanIntegration {
	WorkplanMapping linkTaskWithExternal(WorkPlanIntegrationContext context, WorkplanMapping workplanMapping, ValueSet values);
}
```

- `linkTaskWithExternal()`
It is a callback method invoked when the mapping relationships between PPM Center tasks and the external application are established. It will be run when the Submit button is clicked. `configJson` and `configDisplayJson` in the returned `WorkplanMapping`  object are used to reset the input parameter&#39;s `configJson` and `configDisplayJson`.


#### TimeSheetIntegration

(`com.hp.ppm.integration.tm.TimeSheetIntegration`)

Interface `com.hp.ppm.intergration.pm.TimeSheetIntegration` provides extension on  **PPM time sheet** , which can get time sheet statistics from external applications.

_File: `TimeSheetIntegration.java`_

```
public interface TimeSheetIntegration extends FunctionIntegration {
        List<Field> getMappingConfigurationFields(ValueSet values);
        List<IExternalWorkItem> getExternalWorkItems(TimeSheetIntegrationContext context, ValueSet values);
}
```

-  `getMappingConfigurationFields()`
It is a method that defines the user-input fields for task mapping page. (See UI Widgets section).

-  `getExternalWorkItems()`
It is a callback method invoked when retrieving external items for PPM timesheet.
In this method, you can define your own logic to get `IExternalWorkItem` that will be added to PPM timesheet. The returned result of this method is shown in Figure 12.
	- The returned `IExternalWorkItem` is the interface of an external work item. It should be implemented by connector developers. All property methods of `IExternalWorkItem` will be mapped to the PPM timesheet attributes and actuals.
	- All property methods of `com.hp.ppm.integration.pm.IExternalTask` are mapped to the PPM Center task attributes and actuals.

_File: `SampleTimeSheetIntegration.java`_

```
public class SampleTimeSheetIntegration implements TimeSheetIntegration {

	......

	@Override
	public List<Field> getMappingConfigurationFields(WorkPlanIntegrationContext context,ValueSet values) {
		return Arrays.asList(new Field[]{
		new PlainText(SampleConstants.KEY_USERNAME,"USERNAME","admin",true),
		new PasswordText(SampleConstants.KEY_PASSWORD,"PASSWORD","admin",true)});
	}

	private static final DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");

	@Override
	public List<IExternalWorkItem> getExternalWorkItems(TimeSheetIntegrationContext context, final ValueSet values) {
		final List<IExternalWorkItem> items = getExternalWorkItemsByTasks(context, values);
		return items;
	}

	public List<IExternalWorkItem> getExternalWorkItemsByTasks(TimeSheetIntegrationContext context, final ValueSet values)
	{
		final List<IExternalWorkItem> items = Collections.synchronizedList(new LinkedList<IExternalWorkItem>());
		Date startDate=new Date(114,02,01);
		Date finishDate=new Date(114,02,15);
		items.add(new SampleExternalWorkItem("Meetings",45," Release error",startDate,finishDate));
		items.add(new SampleExternalWorkItem("other",15,"TimeSheet error",startDate,finishDate));
		return items;
	}

	private class SampleExternalWorkItem implements IExternalWorkItem {

		String name="";
		long totalEffort = 0;
		String errorMessage = null;
		Date startDate;
		Date finishDate;
		Hashtable<String, Long> effortList = new Hashtable<>();

		public SampleExternalWorkItem(String Name,long TotalEffort, String ErrorMessage,Date startDate,Date finishDate) {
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
		public double getEffort() {
			return totalEffort;
		}

		@Override
		public String getExternalData() {
			/**
			{
				"serverURL": "https://agilemanager-int.saas.hp.com/",
				"username": "yong-jian.huang@hp.com",
				"password": "1qaz2wsx@HP.com",
				"domain": "saas_qin_zhou_hp_com",
				"project": "integrationproject",
				"release": "ALF - Release Beta",
				"effort": 12,
				"actualEffort":{"dateFormat":"yyyy-MM-dd","effortList":[...,{"date":"2016-03-16","effort":0},...]},
				"errorMessage": "Something is wrong"
			}
			*/

			JSONObject json = new JSONObject();
			json.put("serverURL", " ");
			json.put("username", "tlu@hpe");
			json.put("password", "********");
			json.put("domain", "");
			json.put("project", "");
			json.put("release", "");
			json.put("effort",this.getEffort());
			json.put("errorMessage", "");

			int numOfWorkDays =getDaysDiffNumber(startDate,finishDate);
			if (numOfWorkDays > 0) {
				ExternalWorkItemActualEfforts actual = new ExternalWorkItemActualEfforts();
				Calendar calendar = new GregorianCalendar();
				calendar.setTime(startDate);
				for(int i = 0; i < numOfWorkDays; i++) {
				Long effort = effortList.get(dateFormat.format(calendar.getTime()));
				if(effort == null) effort = 0L;
				actual.getEffortList().put(ExternalWorkItemActualEfforts.dateFormat.format(calendar.getTime()), (double)totalEffort/(double)numOfWorkDays);

				// move to next day
				calendar.add(Calendar.DAY_OF_MONTH, 1);
			}

			json.put(ExternalWorkItemActualEfforts.JSON_KEY_FOR_ACTUAL_EFFORT, actual.toJson());
			return json.toString();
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

_Figure 12 - Sample code (`getExternalWorkItemsByTasks()`) is called in this Timesheet page_
![Sample code to retrieve external work items in timesheets](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_12_getExternalWorkItems_called_timesheet_page.png)

**NOTE**
It is easier to create a new connector based on the source code of the Sample connector.