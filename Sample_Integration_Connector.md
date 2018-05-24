## Integration Connector

The main class of the integration bundle must implement abstract class `com.ppm.integration.agilesdk.IntegrationConnector`, which defines the entry point of the PPM Agile SDK Connectors.

Let's looks at some of the key methods of [`IntegrationConnector`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/IntegrationConnector.html)

- `getExternalApplicationName()` &amp; `getExternalApplicationVersionIndication()`
The two methods define the name and (indicative) version of the external application that this connector can connect to. The name followed by the version number will identify the connector in the PPM integration configuration page.

- `getTargetApplicationIcon()`
This method defines the icon image of the external application. The return string should be in the form of a valid HTTP URL or data URI. This icon will be displayed in related web pages in PPM Center for better user experience. The supported image formats are PNG, JPEG and GIF. Recommend dimension of the image is 16px x 16px. [Data URI](http://en.wikipedia.org/wiki/Data_URI_scheme) scheme is a URI scheme that provides a way to include in-line data in web pages as if they were external resources.

- `getConnectorVersion()`
This method represents the version of your connector. It is not related with the version of the external application or the version of PPM. This number is also displayed on the PPM integrations configuration page.

- `getDriverConfigurationFields()`
This method defines the user-input fields for creating or updating integration instances. In the sample connector described below, some we do include some UI Widgets for demo purpose, even if they are not really used by the work plan or timesheet connectors (see the [UI Widgets section](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Connector_UI_Widgets) for more info).

- `getAgileProjects()`
These "Agile Projects" will be used for Agile Data integration, Request integration &amp; Portfolio Epics integration. They will be selectable in the "Advanced" tab of Integration Configuration page.

- `getIntegrations()`
This method (deprecated in 9.42) defines the implementations of integration points only for Timesheet and Work Plan Integrations and returns one class by integration use case.

- `getIntegrationClasses()`
This method lists all the full names (package + class name) of the implementation of integration points. This method should only return classes for the features that your connector supports. You do not need to implement all integrations, supporting only one (or more) use case is fine. However, each connector can only implement at most one use case. If you want to implement different logic for one use case, you'll need to implement different connectors.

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
    public List<AgileProject> getAgileProjects(ValueSet instanceConfigurationParameters) {
        AgileProject ap1 = new AgileProject();
        ap1.setDisplayName("My Sample Agile Project #1");
        ap1.setValue("sap1");
        AgileProject ap2 = new AgileProject();
        ap2.setDisplayName("My Sample Agile Project #2");
        ap2.setValue("sap2");
        return Arrays.asList(new AgileProject[] {ap1, ap2});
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

    /**
     * This method is deprecated since PPM 9.42 and has been replaced by #getIntegrationClasses(), but we need to keep it here for backward compatibility with PPM 9.41.
     * @see IntegrationConnector#getIntegrations()
     */
    @Override
    public List<FunctionIntegration> getIntegrations() {
        return Arrays.asList(new FunctionIntegration[]{
            new SampleWorkPlanIntegration(),
            new SampleTimeSheetIntegration()
        });
    }

    @Override
    public List<String> getIntegrationClasses() {
        return Arrays.asList(new String[] {"com.ppm.integration.agilesdk.connector.sample.SampleWorkPlanIntegration","com.ppm.integration.agilesdk.connector.sample.SampleTimeSheetIntegration", "com.ppm.integration.agilesdk.connector.sample.SampleAgileDataIntegration",  "com.ppm.integration.agilesdk.connector.sample.SamplePortfolioEpicIntegration", "com.ppm.integration.agilesdk.connector.sample.SampleKpiImportIntegration"});
    }
}
```

All the fields&#39; values may be shown on a page, as shown in the following picture (in page of [web-root\integrationcenter\index.jsp on tab of Hybrid Project]).

_Figure 3 - Sample integration configuration page with the methods function_
![Sample integration configuration page](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/pictures/figure_8_sample_integration_configuration_page.png)

**NOTE:** _It is easier to create a new connector based on the source code of the Sample connector._

[\[_Next: Work Plan Integration_\]](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Sample_Work_Plan)