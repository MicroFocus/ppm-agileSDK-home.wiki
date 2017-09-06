## Agile Data integration

Agile Data integration will import some entities from the agile tool and insert the data in some PPM database tables (`AGILE_DATA_%`) that can then be exposed in PPM Dashboard portlets.

In order to be able to import agile data, you must first select which Agile Projects will have their data imported in the "Advanced" tab of the connector configuration page.

The connector will then be repeatedly invoked for each selected project, and the data will be imported. Note that it is not possible to "share" data between Agile projects, even if they are retrieved from the connector instance: if there is some data shared between projects (for example, teams), they should be returned for each Agile Project.
The only "Shared" information are the Backlog Severity & Configuration information, that can be used to properly render the data in portlets, for example by flagging each status that should mark an agile entity as "Done"

You can find the source code of Sample Connector Agile Data Integration [here](https://github.com/HPSoftware/ppm-agileSDK-home/blob/master/sample-connector/src/com/ppm/integration/agilesdk/connector/sample/SampleAgileDataIntegration.java).

### AgileDataIntegration

The abstract class to extend ([`AgileDataIntegration`](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/agiledata/AgileDataIntegration.html)) contains the following methods:

- `setUp(ValueSet instanceConfiguration, String projectId)`:  This method will be called before importing the "real" agile data for each agile project. In order to improve performance, you can retrieve all agile data from the agile tool in this method, and return it in each of the method retrieving agile entities.

- `getAgileDataBacklogConfig(ValueSet paramValueSet)`: This method returns some metadata on the various statuses & backlog items types: For each possible backlog item type (i.e. "issue type") and status, you can say whether this status should be considered "done" (i.e. completed) and decide on a color to use to render it in portlets where some color can be used.  See [AgileDataBacklogConfig](https://htmlpreview.github.io/?https://raw.githubusercontent.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/agiledata/AgileDataBacklogConfig.html).

- `getAgileDataBacklogSeverity(ValueSet paramValueSet)`: This method returns some metadata on the severity of each backlog item type (severity index & severity label). See [AgileDataBacklogSeverity](https://htmlpreview.github.io/?https://raw.githubusercontent.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/agiledata/AgileDataBacklogSeverity.html).

- `getProjectIdFromAgileProjectValue(String agileProjectValue)`: When you returned the list of available agile projects in the method `getAgileProjects()` `IntegrationConnector`, you may have passed some JSon object to "identify" a specific project. For example, for an Octane workspace, we want to include the id of shared workspace as well as id of workspace. This method will pass you that value, and expects a single Project ID in return, which will be passed to the `setUp()` method. By default, this method will return the value as-is, so you only need to override it if you need a custom logic.

- `get...()` (_programs, teams, releases, sprints, etc._): These are all the methods that will be invoked to retrieve the various Agile Entities. By default, these methods return null, so you only need to override the methods for which you have some data available in your agile tool.

The best source to get more information about these various methods is the [Javadoc](https://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/agiledata/AgileDataIntegration.html).



[\[_Next: Portfolio Epic Integration_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Sample_Portfolio_Epic)