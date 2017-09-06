## KPI Import integration

### KpiImportIntegration

The abstract class to extend ([`KpiImportIntegration`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/kpi/KpiImportIntegration.html)) has only one method:

- `getKpiValues()`:  The connector configuration is passed as a paramter, and a Map of KPI values indexed by KPI IDs should be returned. Note that the KPI values will be recorded in PPM at the date this code is invoked. It is not possible to return a KPI value for a different date.

It is important to note that the `getKpiValues()` method will be called for each configured instance of connector whenever the _"KPI Import Service"_ will run. There is no way for the connector to control when it will run, but the logic of the connector could decide not to return a KPI value, for example if the service runs every 24 hours but that we'd like to import a specific KPI every week or every month.

In order for the connector to get some information on the KPIs available in PPM (_Name, ID, date and value of latest KPI measure_), we introduced the class [`KpiProvider`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/provider/KpiProvider.html). You can see an example of how this `KpiProvider` is used in the below source code of the Sample Connector KPI Import integration.

_File: `SampleKpiImportIntegration.java`_

```
/**
 * This class demonstrate the KPI Import Integration.
 *
 * It expects for a KPI named "Sample KPI" to have been created in PPM, otherwise it will not do anything.
 *
 */
public class SampleKpiImportIntegration extends KpiImportIntegration {

    @Override public Map<Long, Double> getKpiValues(ValueSet instanceConfiguration) {

        Map<Long, Double> kpisToImport = new HashMap<Long, Double>();

        // You need the KPI IDs but you'll usually know a KPI by name. Use #getKpiByName() in order to retrieve the Kpi object and get the ID.
        Kpi sampleKpi = Providers.getKpiProvider().getKpiByName("Sample KPI");

        if (sampleKpi != null) {
            kpisToImport.put(sampleKpi.getId(), new Double(123));
        }

        return kpisToImport;
    }
}
```


The [`KpiProvider`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/provider/KpiProvider.html) gives you the following information:

- `getAllKpis()`: Returns all the KPIs currently created in PPM. You shouldn't call that method in your connector unless you really have to.

- `getKpiById(Long kpiId)`: Returns a Kpi object that contains the name, ID, and type of the KPI.

- `getKpiByName(String kpiId)`: Returns the KPI with this name, or null if no such KPI exists.

- `getLatestKpiValue(Long kpiId)`: Returns a `KpiValue` object that contains the date and the value of the last measure of the Kpi. You should call this method if you want to know when was a KPI value last synchronized ; this is useful if you only want to update a certain KPI at a frequency that is lower than that of the Kpi Import Background Service.

- `searchKpisByName(String searchText)`: Search for the KPIs with a name containing the search String, case insensitive.


[\[_Next: UI Widgets_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_UI_Widgets)
