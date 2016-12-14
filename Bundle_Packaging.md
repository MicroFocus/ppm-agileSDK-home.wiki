# Bundle packaging

## Structure of connector bundle

This is a typical example of package structure of a connector bundle.

```
ppm-941-connector-sample.jar
+ deploy 
  + 941
    + connector-sample
      + deploy.info
      + fs\_war.jar
        + custom-page-for-wp-int.jsp
        + WEB-INF
          + lib
            + ppm-int-connector-sample.jar
              + META-INF
              ¦ + services
              ¦   + com.hp.ppm.integration.IntegrationConnector
              + com
                + hp
                  + ppm
                    + integration
                      + sample
                        + SampleIntegrationConnector.class
                        + SampleWorkPlanIntegration.class
                        + SampleTimeSheetIntegration.class
                        + SampleIntegrationConnector.properties
                        + SampleIntegrationConnector\_fr.properties
```

## How to get a bundle package

In order to get a successful bundle, you should pay attention to the `services` folder and the `deploy.info` file. You can then use an ant script to build the bundle.

### Service Loader Descriptor

'com.hp.ppm.integration.IntegrationConnector' (under folder '/deploy/{PPM\_VERSION}/{BUNDLE\_NAME}/fs\_war.jar/WEB-INF/lib/{JAR\_FILE}/META-INF/services')

It is a duplicate of the file under folder `sample-impl\META-INF\services`. [Service Loader](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) is a simple service-provider loading facility supported by the JDK. PPM integration Agile SDK uses [Service Loader](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) to start your connector code, so you must write the fully qualified class name (including its package) of the class that implements IntegrationConnector as the only line in this file.

In the example above, the file context of `/deploy/940/connector-sample/fs\_war.jar/WEB-INF/lib/ppm-int-connector-sample.jar/META-INF/services/com.hp.ppm.integration.IntegrationConnector` should be:

`com.hp.ppm.integration.sample.SampleIntegrationConnector`

### Deploy.info

Path `/deploy/{PPM\_VERSION}/{BUNDLE\_NAME}/deploy.info`

This file is the standard PPM Center hotfix bundle descriptor. The following section is the template of the file context.

```
# ------------------------------------------------------------
# HPE PPM Integration Connector {CONNECTOR\_DESC}
# ------------------------------------------------------------

DESCRIPTION=&quot;HP PPM Integration Connector {CONNECTOR\_DESC}&quot;
PHASES=&quot;DPL\_FILESYSTEM&quot;
REQUIRES\_SERVER\_STOPPED=1
DEPENDS\_ON\_VERSION={PPM\_MAJOR\_VERSION},{PPM\_PATCH\_VERSION}
```

### Ant Script configuration

The connector bundle fully follows PPM Center hotfix bundle format. **Ant** is recommended to build this bundle. Sample ant configuration file build.xml is attached in the sample code. You could modify property values in build.xml, for example **BUNDLE\_NAME** , **CONNECTOR\_DESC**. Meanwhile, before you run **Ant** command, you should set some environment parameters for command prompt and change some configuration in **env.bat**. Please set ITG\_JROOT with path &quot;&lt;PPM\_HOME&gt;\server\&lt;SERVER\_NAME&gt;\deploy\itg.war\WEB-INF&quot; and set JDK\_LIB\_DIR with JDK7 lib path which contains &quot;rt.jar&quot; and &quot;tools.jar&quot;

_Figure 13 - Example for where to put ant configuration file and env.bat_
![Sample Connector ](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_13_where_to_put_configuration_files.png)

When you package the connector bundle, make sure the following files are correctly updated: Env, Env.bat, Build.xml, Build-connector.xml, Build-properties, Webcontent, META-INF-service, deploy.info.tpl. 

You can execute **env**  first, then execute **ant** under your project folder which contain your **env.bat** and **build.xml** in a command window. This will build a JAR bundle, for example `**ppm-941-Connector-SAMPLE.jar**`.