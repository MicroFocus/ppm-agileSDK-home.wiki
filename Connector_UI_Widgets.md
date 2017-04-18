## UI Widgets

All the user input fields (shortened as  **UIFs** ) on pages related to PPM Agile SDK connectors are wrapped up as UI Widgets Java Classes, available from within the Java code.

### UI widgets on Agile SDK pages

The UI widgets are available on multiple pages:
- Integration configuration page (see Figure 8)
- Work plan task mapping page (see Figure 9)
- Timesheet "import external data" configuration page (see Figure 10)

_Figure 8 - Integration configuration page_
![Integration configuration page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_3_integration_configuration_page.png)

_Figure 9 - Project task mapping page_
![Project task mapping page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_4_task_mapping_page.png)

_Figure 10 - Time sheet import external data configuration page_
![Time sheet import external data configuration page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_5_time_sheet_import_configuration.png)

The set of customized pages include but are not limited to the above pages. All the fields in the green frames on the screenshots are using UIFs.


### All UIFs

Integration Agile SDK uses common JS framework to render these UI widgets in front-end web pages. Each of these widgets contains a label and an input field. All the UIFsare a collection of sub-classes inherited from com.hp.ppm.integration.ui.Field. These UIFs can be found from com.hp.ppm.integration.ui package of ppm-integration-spi.jar.

_Table 1 - All UIFs_

| **UIF&#39;s** class | Label &amp; input field |
| ------------------- | ----------------------- |
| PlainText | ![PlainText](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/PlainText.png) |
| PasswordText | ![PasswordText](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/PasswordText.png) |
| CheckBox | ![CheckBox](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/CheckBox.png) |
| NumberText | ![NumberText](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/NumberText.png) |
| LabelText | ![LabelText](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/LabelText.png) |
| DynamicDropdown | ![DynamicDropdown](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/DynamicDropdown.png) |
| DatePicker | ![DatePicker](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/uiwidgets/DatePicker.png) |
| LineBreaker | LineBreaker is a special type of UIF, purely for page layout turning. A UIF after a LineBreaker will start in a new line. |
| LineHr | LineHr is a special type of UIF, purely for page layout. It is used to show a black break line. |

#### Implementing UIFs

Since all the **UIFs** are a collection of sub-classes inherited from `com.ppm.integration.agilesdk.ui.Field`, this section will first introduce the `Field` class and its methods, and then give some an example of implementing `getStyleDependencies()` and `getFieldAppearance()` methods, then an example of implementing a `DynamicDropdown` that will fill a dropdown list based on the value at runtime of another field.

Base class - `Field.java`

```@XmlRootElement
@XmlType(name = "Field")
public abstract class Field {

    private final String name;
    private final String labelKey;
    private final String defaultValue;
    private final boolean isRequired;
    private final String display;

    Field() {
        this("", "", "", "", false);
    }

    Field(String name, String labelKey, String defaultValue, String display, boolean isRequired) {
        this.name = name;
        this.labelKey = labelKey;
        this.defaultValue = defaultValue;
        this.isRequired = isRequired;
        this.display = display;
    }
                 ............

    @XmlElement(name = "required")
    public boolean isRequired() {
        return this.isRequired;
    }

    @Transient
    @XmlElement(name = "dependencies")
    public List<String> getDependencies() {
        return null;
    }

    @Transient
    @XmlElement(name = "styleDependencies")
    public List<String> getStyleDependencies() {
        return null;
    }

    @Transient
    @XmlElement(name = "FieldAppearance")
    public FieldAppearance getFieldAppearance(ValueSet valueSet){
        return null;
    }

                 ............

    @Transient
    @XmlElement(name = "sensitive")
    /**  If true, field will be encrypted in JSon config **/
    public boolean isSensitive() {
        return false;
    }
}
```

| **Method** | **Description** |
| ---------- | --------------- |
| name | Field name |
| labelKey | The label text appears above the field |
| defaultValue | Default value in the field |
| required | Whether or not a field is required |
| dependencies | Fields on which this field depends on. It is only used in DynamicalDropdown |
| styleDependencies | Fields on which this field&#39;s style depends on, which can be used in all UIFs |
| sensitive | Whether or not this field needs to be encrypted in JSon config |
| FieldAppearance | The style classes change according to the values of specific fields that are specified by stypeDependecies. It is always used combined with styleDependencies. |

##### Example of implementing styleDependencies and FieldAppearance in UIF

_Consider the following code snippet about the `PlainText` UI Widget in `SampleWorkPlanIntegration.java`._ 
The code snippet mainly shows how styleDependencies and FieldAppearance work.

```
new PlainText(SampleConstants.KEY_NAME,"CREATE_RELEASE_NAME","","block",false)
{
    @Override
    public List<String> getStyleDependencies() {
        return Arrays.asList(new String[]{SampleConstants.KEY_CREATE_RELEASE});
    }

    @Override
    public FieldAppearance getFieldAppearance(ValueSet values) {
        return getCreateReleaseFieldsAppearance(values);
    }
}
```

_Figure 11 - Style Dependencies_
![Style Dependencies](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_6_style_dependencies.png)


The code in the Sample connector works as follows:
First, the code overrides the method `getStyleDependencies()` and defines a checkbox field called `IS_CREATE_RELEASE` field which other fields (in the green frame) style depends on. 
Meanwhile, the class `FieldAppearance` is provided in the `getFieldAppearance()` method. 
- The first parameter of 'FieldAppearance' is the DIV classes that can be added to this field. 
- The second parameter represents DIV classes that can be removed from this field. 
`FieldAppearance` supports multiple classes separated with commas. Pay attention to the fact that PPM only supports DIV class &#39;.required&#39; and &#39;.disable&#39; for now. 
You can use your own customized class by adding them to common.css file located in directory `{PPM_HOME}\deploy\itg.war\integrationcenter\css`.

##### Example of implementing `DynamicDropdown`

DynamicDropdown defines drop-down list on pages, whose options can be fetched at runtime dynamically or statically. It should be implemented by connector developers. 

The sample class below shows implementation of a drop-down list, whose options can be retrieved by remote procedure call (RPC). The RPC is authenticated by user-input values of two other UIFs "USERNAME" and "PASSWORD".

_Consider the following code snippet of SampleEntityDropdown in SampleWorkPlanIntegration.java_

```
new SampleEntityDropdown(SampleConstants.KEY_RELEASE,"RELEASE","block",true){

    ......

    @Override
    public List<String> getDependencies(){
        return Arrays.asList(new String[]{
            SampleConstants.KEY_USERNAME,
            SampleConstants.KEY_PASSWORD,
        });
    }

	@Override
	public List<Option> fetchDynamicalOptions(ValueSet values) {

		if(!values.isAllSet(SampleConstants.KEY_BASE_URL)){
			return null;
		}
		
		/* Remote Procedures Calls */

		/* Get available projects, authenticated by valueOfUsername:valueOfPassword */
		
		List<Option> options = new ArrayList<Option>(5);
		options.add(new Option("releaseSample 1","Release Sample 922"));
		options.add(new Option("releaseSample 2","Release Sample 932"));
		options.add(new Option("releaseSample 3","Release Sample 940"));
		options.add(new Option("releaseSample 4","Release Sample 941"));

		/* END-OF-Remote Procedures Calls */
		
		return options;
	}

}
```

_Figure 12 - Data Dependencies_
![Data Dependencies](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_7_data_dependencies.png)


[\[_Next: Labels Translations_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Translations)