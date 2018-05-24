## Timesheet integration

### TimeSheetIntegration

Abstract class `com.ppm.integration.agilesdk.tm.TimeSheetIntegration` provides extension on  **PPM time sheet** , which can get time sheet line data (hours spent each day on work items) from external applications.

Let's look at the key methods of class [`TimeSheetIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/TimeSheetIntegration.html)

-  `getMappingConfigurationFields()`
It is a method that defines the user-input fields for task mapping page. (See the [UI Widgets section](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Connector_UI_Widgets)).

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
	
	@Override
    public List<String> getBestTasksMatches(Map<String, LinkedTaskAgileEntityInfo> candidateTasksInfo, TimeSheetLineAgileEntityInfo timesheetLineAgileEntityInfo) {

        List<String> matchingTaskIds = new ArrayList<>();

        // We'll only return the tasks that are mapped to release 1, in no particular order.
        for (Map.Entry<String, LinkedTaskAgileEntityInfo> entry : candidateTasksInfo.entrySet()) {
            LinkedTaskAgileEntityInfo info = entry.getValue();
            if (info != null && "releaseSample 1".equalsIgnoreCase(info.getReleaseId())) {
                matchingTaskIds.add(entry.getKey());
            }
        }

        return matchingTaskIds;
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
        public TimeSheetLineAgileEntityInfo getLineAgileEntityInfo() {
            // All timesheet lines will be mapped to the same artificial project.
            TimeSheetLineAgileEntityInfo info = new TimeSheetLineAgileEntityInfo("sap1");
            info.setReleaseId("release1");
            info.setTeamId("team1");
            info.setSprintId("sprint1");
            info.setEpicId("epic1");
            info.setFeatureId("feature1");
            info.setBacklogItemId("bi1");
            return info;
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
![Sample code to retrieve external work items in timesheets](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/pictures/figure_12_getExternalWorkItems_called_timesheet_page.png)


### Data model classes

Data model classes are used to exchange data with PPM in the Agile SDK. They contain classes that represent work items as well as their timesheet line actual effort info.

_Table 2 - Data model classes for Timesheet integration_

| Data model class | Description |
| --- | --- |
| [`ExternalWorkItem`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItem.html) | This class represents one timesheet line information. |
| [`ExternalWorkItemEffortBreakdown`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItemEffortBreakdown.html) | This class represents the daily effort (in hours) for one timesheet line.<br> It is returned by the method `#getEffortBreakDown()` of [`ExternalWorkItem`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItem.html). |

The full javadoc of class `ExternalWorkItemEffortBreakdown` is provided [here](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/ExternalWorkItemEffortBreakdown.html), but basically all you have to do in method `#getEffortBreakDown()` is instantiate a new `ExternalWorkItemEffortBreakdown` instance and fill it with daily hour info by calling `#addEffort(java.util.Date day, double effort)` or `#addEffort(java.lang.String date, double effort)` (this method takes date in format "YYYY-MM-DD").

If you want to be able to enable the auto-matching of imported timesheet lines with PPM projects &amp; tasks (introduced in PPM 9.50), you need to implement the method `ExternalWorkItem#getLineAgileEntityInfo()` to return information on the agile entity that this timesheet line is related to, and you can override the method `#getBestTasksMatches()` if you want to change the default auto-matching logic.
Don't forget to enable Server Parameter AUTO_RELATE_TS_EXTERNAL_DATA if you want to auto-match imported timesheet lines with PPM projects and tasks.

[\[_Next: Agile Data Integration_\]](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Sample_Agile_Data)