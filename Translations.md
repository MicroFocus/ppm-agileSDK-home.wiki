# Translation

The properties file with English labels (or whatever base language you'll implement the connector for) should be stored in the properties file `{CLASS_NAME_OF_INTEGRATIONCONNECTOR}.properties`. 

Files with translated labels should be stored in properties files named in the following format: `{CLASS_NAME_OF_INTEGRATIONCONNECTOR}_{SUFFIX_LOCALE}.properties`. For example, `SampleConnector_fr.properties`.

As of PPM 9.41, the supported suffixes of locale in PPM Center are:
- de (German)
- es (Spanish)
- fr (French)
- it (Italian)
- ja (Japanese)
- nl (Dutch)
- pt\_BR (Brazilian Portuguese)
- ru (Russian)
- sv (Swedish)
- tr (Turkish)
- zh\_CN (Simplified Chinese)

All Resource files should be located in the same folder as the class file implementing the interface `IntegrationConnector` (see  [Bundle Packaging](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Bundle_Packaging) section).


[\[_Next: Connector Bundle Packaging_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Bundle_Packaging)