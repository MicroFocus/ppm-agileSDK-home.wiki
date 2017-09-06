## Portfolio Epic integration

When a Portfolio Epic is created in PPM, it can be pushed to some agile tools for execution (to one or more agile projects), and the Story Points progress of all pushed Epics is synchronized back to PPM and aggregated into a single Portfolio Epic progress.

The Portfolio Epic Integration does 2 things:
- Create the Epic in the Agile tool.
- Retrieve the progress (in story points) of the previously created Epic.

### PortfolioEpicIntegration

There are 3 abstract methods to override in this class:

- `createEpicInAgileProject(PortfolioEpicCreationInfo epicInfo, String agileProjectValue, ValueSet instanceConfigurationParameters)`: In this method, you should create the Epic in the Agile Project identified by parameter `agileProjectValue`. The information on the epic to create (name & description) are available in the `PortfolioEpicCreationInfo` parameter. Once the Epic is successfully created, you should return the Epic ID as defined in the Agile Tool - it will be passed back to the connector when synchronizing Epic Story Points progress.

- `getPortfolioEpicSyncInfo(String epicId, String agileProjectValue, ValueSet instanceConfigurationParameters)`: This method should return the Epic progress info (Epic name, Total Story Points &amp; Done Story Points) in an `PortfolioEpicSyncInfo` object. If an exception occurs in this method, the Epic name will be updated to show an error message and hinting at the fact that the Epic might have been deleted in the Agile tool.

- `getEpicURI(String epicId, String agileProjectValue)`: This method should return the URI path that should be added at the end of the BASE_URL defined in the IntegrationConnector configuration parameters. You should NOT include the BASE_URL in the returned value. This will only work properly if the "BASE_URL" parameter is defined and uses this parameter name.

[\[_Next: KPI Import Integration_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Sample_KPI_Import)