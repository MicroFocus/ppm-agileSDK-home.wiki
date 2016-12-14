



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