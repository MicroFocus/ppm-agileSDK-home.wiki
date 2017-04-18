# Getting Started

## Clone Sample Connector repository

Clone this repository (git clone https://github.com/HPSoftware/ppm-agileSDK-home.git). It contains:
- [Source code](https://github.com/HPSoftware/ppm-agileSDK-home/tree/master/Sample_Connector/src) of the Sample connector used for this tutorial
- [Sample connector bundle packages](https://github.com/HPSoftware/ppm-agileSDK-home/tree/master/Sample_Connector/dist), to install it on PPM with kDeploy.sh.
- [Sample connector jar](https://github.com/HPSoftware/ppm-agileSDK-home/tree/master/Sample_Connector/dist/connector-sample-impl.jar) file, if you prefer to install the connector manually.
- [Javadoc](http://htmlpreview.github.io/?https://github.com/HPSoftware/ppm-agileSDK-home/blob/master/docs/index.html) of PPM Agile SDK API

To test the Sample connector, you will need to deploy it on PPM. This can be done in two ways:

1. Deploy the connector bundle package using kDeploy.sh 
2. Deploy the files manually by copying them on PPM server.

The advantage of using kDeploy is that it will keep track of what has been deployed on your server, so it is the preferred option for deployments in Production. 
If you decide to deploy the connector jar file manually, you can [skip the next paragraph](#manually-deploying-the-connector-jar-file).

## Deploying the connector bundle package
If you want to deploy the bundle package with kDeploy.sh, following these steps:

1. Copy ppm-940-Connector-SAMPLE.jar file (or whatever other version of PPM you're using) to the <PPM\_Home> directory.
2. Stop PPM server.
3. Deploy the bundle by running the following commands from the <PPM\_Home>/bin directory:
sh kDeploy.sh –i Connector-SAMPLE
4. Start PPM server.

When the installation completes successfully, the following message is displayed: Deployment Connector-SAMPLE has been successfully installed.

After installing the bundle and logging in PPM, the Sample Connector is added to the Hybrid Project tab on Integration Configurations page (under Open > Administration > Integrations menu).

_Figure 2: Sample Connector in the "Hybrid Project" tab of the Integration Configurations menu_
![Sample Connector ](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_2_sample_connector.png)

If you want to learn more about existing PPM Integrations, refer to the PPM Integrations guide [**hp\_man\_PPM9.40\_Integrations\_PDF**](https://softwaresupport.hpe.com/group/softwaresupport/search-result/-/facetsearch/document/KM02555393).  If you have more questions about deploying the bundle package, you can check in **Chapter 4: Introduction to PPM integration Agile SDK**.

## Manually deploying the connector jar file
To manually deploy an Agile SDK connector on PPM:

1. Stop PPM.
2. Copy the connector jar file to <SERVER\_HOME>/deploy/itg.war/WEB-INF/lib. You may need to copy some extra third party library jars too if the connector requires some, though this should be avoided whenever possible to minimize the risk of jars conflicts in future PPM versions.
3. Copy any web content to <SERVER\_HOME>/deploy/itg.war (there are no web content for the Sample connector).
4. Restart PPM.


[\[_Next: Requirements to build your connector_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Connector_Requirements)