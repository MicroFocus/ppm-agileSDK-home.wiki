## PPM Agile SDK Main Java Classes

Implementing a connector for the PPM Agile SDK requires to extend the following abstract classes:

- [`IntegrationConnector`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/IntegrationConnector.html). This is the entry point when writing a connector.
  - If you want your connector to support work plan integration, [`WorkPlanIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/pm/WorkPlanIntegration.html)
  - If you want your connector to support timesheet integration, [`TimeSheetIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/tm/TimeSheetIntegration.html)
  - If you want your connector to support Agile Data integration, [`AgileDataIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/agiledata/AgileDataIntegration.html)
  - If you want your connector to support Portfolio Epics integration, [`PortfolioEpicIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/epic/PortfolioEpicIntegration.html)
  - If you want your connector to support Request integration, [`RequestIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/dm/RequestIntegration.html)
  - If you want your connector to support KPI Import integration, [`KpiImportIntegration`](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/kpi/KpiImportIntegration.html)

In the following chapter, we'll go through the code of the Sample Connector that implements these classes, to understand the purpose of each method that can or must be overridden.

[\[_Next: Java API by example_\]](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Connector_Java_Interfaces) 