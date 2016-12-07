



## Interfaces

This section discusses data interfaces and integration interfaces.

### Data interfaces

Data interfaces abstract data model to make it consistent with PPM models in integration interfaces. Data interfaces contain a set of interfaces such as ItaskActual, IExternalTask, IExternalTask,  ExternalWorkItemActualEfforts and so on.

The following table describes what each data interface represents and where to get them in PPM Integration Agile SDK.

Table 2 Data interfaces

| Data interface | Description |
| --- | --- |
| ItaskActual |
- ItaskActual is a data interface to represent TaskActual in PPM
- It will be used as returned result in method getActuals() in another data interface IExternalTask.
 |
| IExternalTask |
- IExternalTask is a data interface to represent Task in PPM.
- It will be used as returned result in method getRootTasks() in another data interface IExternalWorkPlan.
 |
|
##### IExternalWorkPlan
  |
- IExternalWorkPlan is a data interface to represent WorkPlan in PPM.
- It will be used as returned result in method getExternalWorkPlan(WorkPlanIntegrationContext context, ValueSet values) in integration interface WorkPlanIntegration.
 |
|
##### ExternalWorkItemActualEfforts
  | See more details in ExternalWorkItemActualEfforts. |

#### ExternalWorkItemActualEfforts

 com.hp.ppm.integration.tm.ExternalWorkItemActualEffors provides data class of external work item&#39;s actual efforts. It contains actual daily effort, which can be got from the 3rd-party application. The class is used as content of external data which can be got through method getExternalData in another data IExternalWorkItem.

_ExternalWorkItemActualEfforts class in SampleTimeSheetIntegration.java_

public class ExternalWorkItemActualEfforts {

        public static final String JSON\_KEY\_FOR\_ACTUAL\_EFFORT = &quot;actualEffort&quot;;

        private static final String dateFormatStr = &quot;yyyy-MM-dd&quot;;

        public static final DateFormat dateFormat = new SimpleDateFormat(dateFormatStr);

        public DateFormat getDateFormat() {

                return dateFormat;

        }

        private HashMap&lt;String, Double&gt; effortList = new HashMap&lt;&gt;();

        public HashMap&lt;String, Double&gt; getEffortList() {

                return effortList;

        }

        public JSONObject toJson() {

                List&lt;Map.Entry&lt;String, Double&gt;&gt; list = new ArrayList&lt;Map.Entry&lt;String,       Double&gt;&gt;(effortList.entrySet());

               Collections.sort(list, new Comparator&lt;Map.Entry&lt;String, Double&gt;&gt;() {

                public int compare(Entry&lt;String, Double&gt; o1, Entry&lt;String, Double&gt; o2) {

                       return o1.getKey().compareTo(o2.getKey());

                   }

               });

                JSONArray effortListArr = new JSONArray();

                for (Map.Entry&lt;String, Double&gt; entry : list) {

                        JSONObject effortByDay = new JSONObject();

                        effortByDay.put(&quot;date&quot;, entry.getKey());

                        effortByDay.put(&quot;effort&quot;, entry.getValue());

                        effortListArr.add(effortByDay);

                }

                JSONObject actualEffort = new JSONObject();

                actualEffort.put(&quot;dateFormat&quot;, dateFormatStr);

                actualEffort.put(&quot;effortList&quot;, effortListArr);

                return actualEffort;

        }

}



- getDateFormat

The method defines the pre-defined DateFormat that will be used as DateFormat to analyze the Json string.

- getEffortList

The method will return work items&#39;s list of daily effort in the period of timesheet. Every item of the list will be stored as one item of HashMap. Its format will be shown like: {&quot;date&quot;:&quot;2016-01-01&quot;,&quot;effort&quot;:1}.

-  toJson

The method transforms the private property effortList to JsonObject while the items in the JsonObject are sorted according to the date descendingly. Its format will be shown like the following example: {&quot;dateFormat&quot;:&quot;yyyy-MM-dd&quot;,&quot;effortList&quot;:[{&quot;date&quot;:&quot;2016-09-01&quot;,&quot;effort&quot;:1}, {&quot;date&quot;:&quot;2016-09-02&quot;,&quot;effort&quot;:2}, {&quot;date&quot;:&quot;2016-09-02&quot;,&quot;effort&quot;:2}]}]}.

**NOTE**

You must use &quot;YYYY-MM-DD&quot; as the DateFormat string.

### Integration interfaces

The main class of the integration bundle must implement integration interface com.hp.ppm.integration.IntegrationConnector, which defines the entry point of the integration bundle.

#### IntegrationConnector

(com.hp.ppm.integration.IntegrationConnector)

_File:_  _IntegrationConnector.java_

public interface IntegrationConnector {

String getTargetApplication();

String getTargetApplicationVersion();

String getTargetApplicationIcon();

List&lt;Field&gt; getDriverConfigurationFields();

List&lt;FunctionIntegration&gt; getIntegrations();

IntegrationConnectorInstance getBuildinInstance();}

- getTargetApplication &amp; getTargetApplicationVersion

The two methods define the name and version of the external application. The name followed by the version number is the text identifier of this bundle.

- getTargetApplicationIcon

This method defines the icon image of the external application. The return string should be in the form of a valid HTTP URL or data URI. This icon will be displayed in related web pages in PPM Center for better user experience. The supported image formats are PNG, JPEG and GIF. Recommend dimension of the image is 16px x 16px. [Data URI](http://en.wikipedia.org/wiki/Data_URI_scheme) scheme is a URI scheme that provides a way to include in-line data in web pages as if they were external resources.

- getDriverConfigurationFields

This method defines the user-input fields for creating or updating integration instances. In the sample shown above, some kinds of UI Widgets are used here (see UI Widgets section).

-   getIntegrations

This method defines the implementations of integration points.  So far, PPM provides two integration points interfaces. One is work plan, and the other is time sheet.

**NOTE**

Integration points are defined as sub-interfaces of com.hp.ppm.integration.FunctionIntegration. They specify the interactions and exchange data format between PPM Center and external applications.

_File:_  _SampleIntegrationConnector.java_

public class SampleIntegrationConnector implements IntegrationConnector {

        @Override

        public String getTargetApplication() {

                return &quot;Sample Connector&quot;;

        }

        @Override

        public String getTargetApplicationVersion() {

                return &quot;1.0&quot;;

        }

        @Override

        public String getTargetApplicationIcon(){

                return &quot;data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAApBJREFUeNqkUs9PE0EUftPdttvttqVVW6gEf4ClBpuKGmM8EI1GOTQSPfoXGOViohdvJt5JMHrxoIkXbwRU8GgkGMPBiJVGKEqElgplodt2d9vu7K4z25baM5N8+97Oe983b948ZJom7Gex1if2DgDZAGwM+UOdgFCCOOcJuht5GYJ5ME2SaP4FQyfGAJxM1AX+W8O8i7137nR3f6T3YEhwO920wHK5Ki/9yl/6+j07oqjaM5L3oa2CJjng4x7dSsQGDd0QNnN52GzFvJFjAW/v0UDX1Myib7egQFOkIWB28RwzOjJ8crAolQRJKsL7p7G20h6OpSErOoRrl/sGp6Z/jKoVfYFs52xW1NAT8VNd/cViSZBlBWhjx1+nLMzM5qyU6BEH0FhVVYVIb6CfcvYqMHV8IdwphKRCce/EyU+yRRiKixDkNyC9UoBUSgKGZcDn84coh6S9qF/BwN2MDXhd1wFjHaRiGRS1AmejHNy+7ofUqgITHxWwsU6gj65pmKecVg8MjDDGSK1ikEoVMAwEiGHh8Z0eK/zk1SawTmGvOgOxiHJaAjrOiDuqItcYgXG4gWkk3njwx7IO3t/WUK1SUyiH+o0m4vn1NXGL473g4DwWEBmsuZdnLFC/uU9REEt5ymkJ6HhyfXk1TWqT7ZwX7E4PsA6+Na7Ep3sUWAN5ez2zTDmtK5hGrqYq48nZWd/A0NWYy9PhZjkBroz+tsKeQ8ctq0i78tKXuSSuKONk7HPtk2ga00o+i769fXM/HI2fCPYNHPAFI646cUfdWlkUN34upLVadQxx3mlodArRoWEOPyfX0MBUC2BW5DAZjJskdpGgpyG/RvCZPM0E4twbyNVB+HbQs3frAvtZ/wQYAIlLIa+ciRrSAAAAAElFTkSuQmCC&quot;;

        }

        @Override

        public List&lt;Field&gt; getDriverConfigurationFields() {

                SelectList list = new

        SelectList(SampleConstants.APP\_CLIENT\_TYPE,&quot;CLIENT\_TYPE&quot;,&quot;3002&quot;,true);

                list.addLevel(SampleConstants.APP\_CLIENT\_TYPE, &quot;CLIENT\_TYPE&quot;);

                list.addOption(new Option(&quot;3000&quot;,&quot;Manager&quot;));

                list.addOption(new Option(&quot;3001&quot;,&quot;employee&quot;));

                list.addOption(new Option(&quot;3002&quot;,&quot;big boss&quot;));

                return Arrays.asList(new Field[]{

        new PlainText(SampleConstants.APP\_CLIENT\_ID, &quot;CLIENT\_ID&quot;, &quot;&quot;,&quot;&quot;, true),

        new PasswordText(SampleConstants.APP\_CLIENT\_SECRET, &quot;CLIENT\_SECRET&quot;, &quot;&quot;, &quot;&quot;, true),

        new LineBreaker(),

        list,

        new LineBreaker(),

        new PlainText(SampleConstants.KEY\_BASE\_URL, &quot;BASE\_URL&quot;, &quot;https://agilemanager-int.saas.hp.com&quot;, &quot;&quot;,true),

        new LineBreaker(),

        new PlainText(SampleConstants.KEY\_PROXY\_HOST,&quot;PROXY\_HOST&quot;,&quot;&quot;,&quot;&quot;,false),

        new PlainText(SampleConstants.KEY\_PROXY\_PORT,&quot;PROXY\_PORT&quot;,&quot;&quot;,&quot;&quot;,false),

        new CheckBox(SampleConstants.KEY\_USE\_GLOBAL\_PROXY,&quot;USE\_GLOBAL\_PROXY&quot;,&quot;&quot;,false),

        new LineBreaker(),

                });

        }

        @Override

        public List&lt;FunctionIntegration&gt; getIntegrations() {

                return Arrays.asList(new FunctionIntegration[]{

                        new SampleWorkPlanIntegration(),

                        new SampleTimeSheetIntegration()

                });

        }

        @Override

        public IntegrationConnectorInstance getBuildinInstance() {

                // TODO Auto-generated method stub

                return null;

        }

}

All the fields&#39; values may be shown on a page, as shown in the following picture (in page of [web-root\integrationcenter\index.jsp on tab of Hybrid Project]).

Figure 9 SAMPLE integration configuration page with the methods function

#### WorkPlanIntegration

(com.hp.ppm.integration.pm. WorkPlanIntegration since PPM Center 9.30)

The interface com.hp.ppm.intergration.pm.WorkPlanIntegration provides extension on  **PPM work plan** , which can synchronize tasks from external applications, such as  **RALLY**  and  **VERSIONONE**. It is a kind of integration point, so it must extendFunctionIntegration.

_File:_  _WorkPlanIntegration.java_

package com.hp.ppm.integration.pm;

public interface WorkPlanIntegration extends FunctionIntegration {

    List&lt;Field&gt; getMappingConfigurationFields(WorkPlanIntegrationContext context, ValueSet values);

    boolean linkTaskWithExternal(WorkPlanIntegrationContext context, ValueSet values);

    boolean unlinkTaskWithExternal(WorkPlanIntegrationContext context, ValueSet values);

    IExternalWorkPlan getExternalWorkPlan(WorkPlanIntegrationContext context, ValueSet values);

    String getCustomDetailPage();

}

- getMappingConfigurationFields

This method defines the user-input fields for task mapping page. (See UI Widgets section). All the fields will show on Figure 10 (for example username, password and so on).

- linkTaskWithExternal

This method is callback method when the mapping relationships between PPM Center tasks and the external application are established. It will execute when the Submit button is clicked.

- unlinkTaskWithExternal

This method is callback method when the mapping relationships between PPM Center tasks and the external application are deleted.

- getExternalWorkPlan

This method should implement how to retrieve data from the external application. It will be called when background service External Work Plan Sync is run to synchronize tasks from 3rd-party tools.

- The returned IExternalWorkPlan is declared as task tree with multiple root tasks com.hp.ppm.integration.pm.IExternalTask. And this tree will be appended as sub-tree onto the mapped task in PPM Center. Meanwhile,com.hp.ppm.integration.pm.ITaskActual is used in IExternalTask to act as a data interface that stores task actual.
- All property methods of com.hp.ppm.integration.pm.IExternalTask are mapped to the PPM Center task attributes and actuals.

- getCustomDetailPage

This method defines the URL of customized page, which will be displayed in the &quot;Hybrid Project&quot; tab on the Task Details page of the mapped task. Any page in the standard PPM Center instance or customized page can be referenced by this method.

_File:_  _SampleWorkPlanIntegration.java_

public class SampleWorkPlanIntegration implements WorkPlanIntegration {

......

@Override

public List&lt;Field&gt; getMappingConfigurationFields(WorkPlanIntegrationContext context,ValueSet values) {

String strTemp=&quot;yyyy-MM-dd HH:mm:ss&quot;;

try {

        java.util.Date endd = new SimpleDateFormat(&quot;yyyy-MM-dd HH:mm:ss&quot;).parse(&quot;2009-10-10 00:00:00&quot;);

        return Arrays.asList(new Field[]{

        new PlainText(SampleConstants.KEY\_USERNAME,&quot;USERNAME&quot;,&quot;&quot;,&quot;block&quot;,true),

        new PasswordText(SampleConstants.KEY\_PASSWORD,&quot;PASSWORD&quot;,&quot;&quot;,&quot;block&quot;,true),

        new LineBreaker(),

        new SampleEntityDropdown(SampleConstants.KEY\_RELEASE,&quot;RELEASE&quot;,&quot;block&quot;,true){ ... },

        new LineBreaker(),

        new LineBreaker(),

        new LineHr(),

        new LableText(&quot;&quot;, &quot;NEW\_RELEASE\_INFORMATION&quot;,&quot;block&quot;,false),

        new LineBreaker(),

        new CheckBox(SampleConstants.KEY\_CREATE\_RELEASE,&quot;IS\_CREATE\_RELEASE&quot;,&quot;block&quot;,false),

        new LineBreaker(),

        new PlainText(SampleConstants.KEY\_NAME,&quot;CREATE\_RELEASE\_NAME&quot;,&quot;&quot;,&quot;block&quot;,false){ ...},

        new DatePicker(SampleConstants.KEY\_START\_TIME,&quot;CREATE\_RELEASE\_START\_TIME&quot;,new

                SimpleDateFormat(strTemp).format(endd),&quot;block&quot;,false

        new LineBreaker(),

        new NumberText(SampleConstants.KEY\_SPRINT\_DURATION,&quot;CREATE\_RELEASE\_SPRINT\_DURATION&quot;,

                &quot;&quot;,&quot;block&quot;,false){ ... },

});

}

@Override

public boolean linkTaskWithExternal(WorkPlanIntegrationContext context,ValueSet values) {

return false;

}

@Override

public IExternalWorkPlan getExternalWorkPlan(WorkPlanIntegrationContext context,ValueSet values) {

                SampleTaskData smpData=new SampleTaskData();

                Date start\_date=new Date(116,9,01);

                Date end\_date=new Date(116,9,06);

                smpData.AddDataToFieldDict(&quot;start-date&quot;,start\_date.toString());

                smpData.AddDataToFieldDict(&quot;end-date&quot;,end\_date.toString());

                smpData.AddDataToFieldDict(&quot;name&quot;,&quot;Sample Task &quot; + 3001);

                smpData.AddDataToFieldDict(&quot;id&quot;,&quot;3001&quot;);

                smpData.AddDataToFieldDict(&quot;owner-role&quot;,&quot;Dev&quot;);

                smpData.AddDataToFieldDict(&quot;owner-id&quot;,&quot;600127&quot;);

                TaskStatus statue=TaskStatus.IN\_PLANNING;

                final SampleIExternalTask workPlan=new SampleIExternalTask(smpData,statue);

                SampleTaskData smpData2=new SampleTaskData();

                TaskStatus statue2=TaskStatus.IN\_PLANNING;

                Date start\_date2=new Date(116,10,01);

                Date end\_date2=new Date(116,10,06);

                smpData2.AddDataToFieldDict(&quot;start-date&quot;,start\_date2.toString());

                smpData2.AddDataToFieldDict(&quot;end-date&quot;,end\_date2.toString());

                smpData2.AddDataToFieldDict(&quot;name&quot;,&quot;Sample Task &quot; + 3001);

                smpData2.AddDataToFieldDict(&quot;id&quot;,&quot;3001&quot;);

                smpData2.AddDataToFieldDict(&quot;owner-role&quot;,&quot;Dev&quot;);

                smpData2.AddDataToFieldDict(&quot;owner-id&quot;,&quot;600127&quot;);

                smpData2.AddDataToFieldDict(&quot;name&quot;,&quot;Sample Task &quot; + 3002);

                final SampleIExternalTask workPlan2=new

                        SampleIExternalTask(smpData2,statue2);

                //

                return new IExternalWorkPlan(){

                        @Override

                        public List&lt;IExternalTask&gt; getRootTasks() {

                                return Arrays.asList(new IExternalTask[]{

                                                workPlan,

                                                workPlan2});

                        }

                };

}

@Override

public boolean unlinkTaskWithExternal(WorkPlanIntegrationContext context,ValueSet values) {

// TODO Auto-generated method stub

return false;

}

@Override

public String getCustomDetailPage() {

// TODO Auto-generated method stub

return null;

}

}

Figure 10 SAMPLE code (getMappingConfigurationFields) is called in project task mapping page

The following picture is the last step when mapping PPM task with agile tool. It will show custom page that returns as a result of function getCustomDetailPage. The page will show at the green frame part in Figure 11.

Figure 11 SAMPLE code (getCustomDetailPage) is called in this page

**NOTE**

The following two lines can be inserted into custom jsp page to retrieve run-time context and parameters.

&lt;%@ include file=&quot;/integrationcenter/sdk/include-workplan-integration.jsp&quot; %&gt;

&lt;%

    ValueSet values = (ValueSet) request.getAttribute(JspConstants.WORKPLAN\_INTEGRATION\_VALUE\_SET);

    WorkPlanIntegrationContext context = (WorkPlanIntegrationContext) request.getAttribute(JspConstants.WORKPLAN\_INTEGRATION\_CONTEXT);

%&gt;

Figure 12 SAMPLE code (getExternalWorkPlan) is called in background



#### WorkPlanIntegration2

(com.hp.ppm.integration.pm. WorkPlanIntegration2, since PPM Center 940)

The interface com.hp.ppm.intergration.pm.WorkPlanIntegration2 provides extension on  **PPM work plan**. It extends WorkPlanIntegration and overrides function linkTaskWithExternal. It is an integration point.

_File:_  _WorkPlanIntegration2.java_

public interface WorkPlanIntegration2 extends WorkPlanIntegration {

WorkplanMapping linkTaskWithExternal(WorkPlanIntegrationContext context, WorkplanMapping workplanMapping, ValueSet values);

}

- linkTaskWithExternal

It is a callback method when the mapping relationships between PPM Center tasks and the external application are established. And it will execute when the Submit button is clicked.  configJson and configDisplayJson in the returned WorkplanMapping are used to reset the input parameter&#39;s configJson and configDisplayJson.



#### TimeSheetIntegration

(com.hp.ppm.integration.tm. TimeSheetIntegration, since PPM Center 930)

Interface com.hp.ppm.intergration.pm.TimeSheetIntegration provides extension on  **PPM time sheet** , which can get time sheet statistics from external applications, such as  **RALLY** and  **VERSIONONE**.

_File:_  _TimeSheetIntegration.java_

public interface TimeSheetIntegration extends FunctionIntegration {

        List&lt;Field&gt; getMappingConfigurationFields(ValueSet values);

        List&lt;IExternalWorkItem&gt; getExternalWorkItems(TimeSheetIntegrationContext context, ValueSet values);

}

-  getMappingConfigurationFields

It is a method that defines the user-input fields for task mapping page. (See UI Widgets section).

-  getExternalWorkItems

It is a callback methodwhen getting external item from PPM timesheet is established.

In this method, you can define your own logic to get IExternalWorkItem that will be integrated to PPM. The return result of this method will be shown in Figure 13.

- The returned IExternalWorkItem is data interface of external work item. It should be implemented by connector developers. And all property methods of IExternalWorkItem will be mapped to the PPM timesheet attributes and actuals.
- All property methods of com.hp.ppm.integration.pm.IExternalTask are mapped to the PPM Center task attributes and actuals.

_File:_  _SampleTimeSheetIntegration.java_

public class SampleTimeSheetIntegration implements TimeSheetIntegration {

......

@Override

public List&lt;Field&gt; getMappingConfigurationFields(WorkPlanIntegrationContext context,ValueSet values) {

        return Arrays.asList(new Field[]{

         new PlainText(SampleConstants.KEY\_USERNAME,&quot;USERNAME&quot;,&quot;admin&quot;,true),

         new PasswordText(SampleConstants.KEY\_PASSWORD,&quot;PASSWORD&quot;,&quot;admin&quot;,true)});

}

private static final DateFormat dateFormat = new SimpleDateFormat(&quot;yyyy-MM-dd&quot;);

@Override

public List&lt;IExternalWorkItem&gt; getExternalWorkItems(TimeSheetIntegrationContext context, final ValueSet values) {

        final List&lt;IExternalWorkItem&gt; items = getExternalWorkItemsByTasks(context, values);

        return items;

}

public List&lt;IExternalWorkItem&gt; getExternalWorkItemsByTasks(TimeSheetIntegrationContext context, final ValueSet values)

{

        final List&lt;IExternalWorkItem&gt; items = Collections.synchronizedList(

        new LinkedList&lt;IExternalWorkItem&gt;());

        Date startDate=new Date(114,02,01);

        Date finishDate=new Date(114,02,15);

        items.add(new SampleExternalWorkItem(&quot;Meetings&quot;,45,&quot; Release

                error&quot;,startDate,finishDate));

        items.add(new SampleExternalWorkItem(&quot;other&quot;,15,&quot;TimeSheet

                error&quot;,startDate,finishDate));

        return items;

}

private class SampleExternalWorkItem implements IExternalWorkItem {

        String name=&quot;&quot;;

        long totalEffort = 0;

        String errorMessage = null;

        Date startDate;

        Date finishDate;

        Hashtable&lt;String, Long&gt; effortList = new Hashtable&lt;&gt;();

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

        public double getEffort() {

                return totalEffort;

        }

        @Override

        public String getExternalData() {

        /\*\*

        {

        &quot;serverURL&quot;: &quot;https://agilemanager-int.saas.hp.com/&quot;,

        &quot;username&quot;: &quot;yong-jian.huang@hp.com&quot;,

        &quot;password&quot;: &quot;1qaz2wsx@HP.com&quot;,

        &quot;domain&quot;: &quot;saas\_qin\_zhou\_hp\_com&quot;,

        &quot;project&quot;: &quot;integrationproject&quot;,

        &quot;release&quot;: &quot;ALF - Release Beta&quot;,

        &quot;effort&quot;: 12,

        &quot;actualEffort&quot;:{&quot;dateFormat&quot;:&quot;yyyy-MM-dd&quot;,&quot;effortList&quot;:[...,{&quot;date&quot;:&quot;2016-03-16&quot;,&quot;effort&quot;:0},...]},

        &quot;errorMessage&quot;: &quot;Something is wrong&quot;

        }

        \*/

        JSONObject json = new JSONObject();

        json.put(&quot;serverURL&quot;, &quot; &quot;);

        json.put(&quot;username&quot;, &quot;tlu@hpe&quot;);

        json.put(&quot;password&quot;, &quot;\*\*\*\*\*\*\*\*&quot;);

        json.put(&quot;domain&quot;, &quot;&quot;);

        json.put(&quot;project&quot;, &quot;&quot;);

        json.put(&quot;release&quot;, &quot;&quot;);

        json.put(&quot;effort&quot;,this.getEffort());

        json.put(&quot;errorMessage&quot;, &quot;&quot;);

        int numOfWorkDays =getDaysDiffNumber(startDate,finishDate);

        if (numOfWorkDays &gt; 0) {

                ExternalWorkItemActualEfforts actual = new ExternalWorkItemActualEfforts();

                Calendar calendar = new GregorianCalendar();

                calendar.setTime(startDate);

                for(int i = 0; i &lt; numOfWorkDays; i++) {

                Long effort = effortList.get(dateFormat.format(calendar.getTime()));

                if(effort == null) effort = 0L;

                                                actual.getEffortList().put(ExternalWorkItemActualEfforts.dateFormat.format(calendar.getTime()), (double)totalEffort/(double)numOfWorkDays);

                // move to next day

                calendar.add(Calendar.DAY\_OF\_MONTH, 1);

        }

                                                                json.put(ExternalWorkItemActualEfforts.JSON\_KEY\_FOR\_ACTUAL\_EFFORT, actual.toJson());

        }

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

                end.set(Calendar.HOUR\_OF\_DAY,23);

                end.set(Calendar.MINUTE,59);

                end.set(Calendar.SECOND,59);

                end.set(Calendar.MILLISECOND,999);

                Calendar dayDiff =  Calendar.getInstance();

                dayDiff.setTime(startDate);

                int diffNumber  = 0;

                while (dayDiff.before(end)) {

                        diffNumber ++;

                        dayDiff.add(Calendar.DAY\_OF\_MONTH, 1);

                }

                return diffNumber;

        }

        }

}

Figure 13 SAMPLE code (getExternalWorkItemsByTasks) is called in this page



**NOTE**

It is a better choice to create a new connector based on sample  code.



# Globalization resources

Files for globalization purpose should be named in the format: {CLASS\_NAME\_OF\_INTEGRTIONCONNECTOR}\_{SUFFIX\_LOCALE}.properties. Forexample, SampleConnector\_fr.properties .

All supported suffixes of locale in PPM Center are ar(Arabic),de(German),es(Spanish),fr(Franch),it(Italian),ja(Japanese),ko(Korean),nl(Dutch),pt\_BR(Portuguess),ru(Russian),sv(Swedish),tr(Turkish),zh\_CN(Chinese).

Resource files should be packed in the same folder of the class file derived from the sub-class of IntegrationConnector (see  [Bundle Packaging](../../N:%5CK%5C01%5CSourceCode%5Cjava%5Cmodules%5Cintegrationcenter%5Cdoc%5CDevelopment%20Guide%20for%20PPM%20Integration%20Bundle.html#bundle-packaging) section). Developer can define your own language resource files (among PPM supported locale) following the above format style.

# Bundle packaging

## Structure of connector bundle

This is a typical example of package structure of a connector bundle.

ppm-940-connector-sample.jar

└ deploy

  └ 940

    └ connector-sample

      ├ deploy.info

      └ fs\_war.jar

        ├ custom-page-for-wp-int.jsp

        └ WEB-INF

          └ lib

            └ ppm-int-connector-sample.jar

              ├ META-INF

              │ └ services

              │   └ com.hp.ppm.integration.IntegrationConnector

              └ com

                └ hp

                  └ ppm

                    └ integration

                      └ sample

                        ├ SampleIntegrationConnector.class

                        ├ SampleWorkPlanIntegration.class

                        ├ SampleTimeSheetIntegration.class

                        ├ SampleIntegrationConnector.properties

                        └ SampleIntegrationConnector\_zh\_CN.properties

## How to get a bundle package

In order to get a successful bundle, you should pay attention to services and deploy.info  files. Besides that, you should configuration ant script. If configuration is correct, you could get a bundle after executing the right commands.

### Service Loader Descriptor

com.hp.ppm.integration.IntegrationConnector (under folder /deploy/{PPM\_VERSION}/{BUNDLE\_NAME}/fs\_war.jar/WEB-INF/lib/{JAR\_FILE}/META-INF/services)

It is a duplicate of the file underfoldersample-impl\META-INF\services. [Service Loader](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) is a simple service-provider loading facility supported by JDK. As PPM integration Agile SDK uses [**Service Loader**](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) to start your connector code. You must write the class name including its package path which class implement IntegrationConnector as the only line on this file.

In the example above, the file context of/deploy/940/connector-sample/fs\_war.jar/WEB-INF/lib/ppm-int-connector-sample.jar/META-INF/services/com.hp.ppm.integration.IntegrationConnector should be

com.hp.ppm.integration.sample.SampleIntegrationConnector

### Deploy.info

Path /deploy/{PPM\_VERSION}/{BUNDLE\_NAME}/deploy.info

This file is the standard PPM Center hotfix bundle descriptor. The following section is the template of the file context.

# ------------------------------------------------------------

# HP PPM Integration Connector {CONNECTOR\_DESC}

# ------------------------------------------------------------

DESCRIPTION=&quot;HP PPM Integration Connector {CONNECTOR\_DESC}&quot;

PHASES=&quot;DPL\_FILESYSTEM&quot;

REQUIRES\_SERVER\_STOPPED=1

DEPENDS\_ON\_VERSION={PPM\_MAJOR\_VERSION},{PPM\_PATCH\_VERSION}

### Ant Script configuration

The connector is a kind of bundle in form. It fully follows PPM Center hotfix bundle format. **Ant** is recommended to produce this bundle. Sample ant configuration file build.xml is attached in sample code. You could modify property value in build.xml, for example **BUNDLE\_NAME** , **CONNECTOR\_DESC**. Meanwhile, before you run **Ant** command, you should set some environment parameters for command prompt and change some configuration in **env.bat**. Please set ITG\_JROOT with path &quot;&lt;PPM\_HOME&gt;\server\&lt;SERVER\_NAME&gt;\deploy\itg.war\WEB-INF&quot; and set JDK\_LIB\_DIR with JDK7 lib path which contains &quot;rt.jar&quot; and &quot;tools.jar&quot;

Figure 14 Example for where to put ant configuration file and env.bat.

If you want to bundle packaging, these file below should be included: Env, Env.bat, Build.xml, Build-connector.xml, Build-properties, Webcontent, META-INF-service, deploy.info.tpl. After that, You could execute **env**  first, then execute **ant** under your project folder which contain your **env.bat** and **build.xml** in Dos. Then, you can get a JAR bundle, for example **ppm-940-Connector-SAMPLE.jar**.