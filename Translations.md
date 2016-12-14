# Translation

The properties file with English labels (or whatever base language you'll implement the connector for) should be stored in the properties file `{CLASS\_NAME\_OF\_INTEGRATIONCONNECTOR}.properties`. 

Files with translated labels should be stored in properties files named in the following format: `{CLASS\_NAME\_OF\_INTEGRATIONCONNECTOR}\_{SUFFIX\_LOCALE}.properties`. For example, `SampleConnector\_fr.properties`.

As of PPM 9.40, the supported suffixes of locale in PPM Center are:
- ar (Arabic)
- de (German)
- es (Spanish)
- fr (French)
- it (Italian)
- ja (Japanese)
- ko (Korean)
- nl (Dutch)
- pt\_BR (Brazilian Portuguese)
- ru (Russian)
- sv (Swedish)
- tr (Turkish)
- zh\_CN (Simplified Chinese)

All Resource files should be located in the same folder as the class file implementing the interface `IntegrationConnector` (see  [Bundle Packaging](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Bundle_Packaging) section).
