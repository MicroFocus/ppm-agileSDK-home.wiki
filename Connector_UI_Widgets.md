## UI widgets

All the user input fields (shortened as  **UIFs** ) on pages related to PPM Agile SDK connectors are wrapped up as UI Widgets Java Classes, available from within the Java code.

### UI widgets on customized pages

The UI widgets are available on multiple pages:
- integration configuration page (see Figure 3)
- project task mapping page (see Figure 4)
- Time sheet import external data configuration page (see Figure 5)

_Figure 3 - Integration configuration page_
![Integration configuration page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_3_integration_configuration_page.png)

_Figure 4 - Project task mapping page_
![Project task mapping page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_4_task_mapping_page.png)

_Figure 5 - Time sheet import external data configuration page_
![Time sheet import external data configuration page](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_5_time_sheet_import_configuration.png)

The set of customized pages include but are not limited to the above pages. All the fields in the green frames on the tutorial screenshots are customized fields using provided UI widgets.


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

Since all the **UIFs** are a collection of sub-classes inherited from `com.hp.ppm.integration.ui.Field`, this section will first introduce the `Field` class and its methods, and then gives some an example of implementing `getStyleDependencies()` and `getFieldAppearance()` methods, then an example of implementing a `DynamicalDropdown`.

Base class - `Field.java`

```@XmlRootElement
@XmlType(name = &quot;Field&quot;)
public abstract class Field {

    private final String name;
    private final String labelKey;
    private final String defaultValue;
    private final boolean isRequired;
    private final String display;

    Field() {
        this(&quot;&quot;, &quot;&quot;, &quot;&quot;, &quot;&quot;, false);
    }

    Field(String name, String labelKey, String defaultValue, String display, boolean isRequired) {
        this.name = name;
        this.labelKey = labelKey;
        this.defaultValue = defaultValue;
        this.isRequired = isRequired;
        this.display = display;
    }
                 ............

    @XmlElement(name = &quot;required&quot;)
    public boolean isRequired() {
        return this.isRequired;
    }

    @Transient
    @XmlElement(name = &quot;dependencies&quot;)
    public List&lt;String&gt; getDependencies() {
        return null;
    }

    @Transient
    @XmlElement(name = &quot;styleDependencies&quot;)
    public List&lt;String&gt; getStyleDependencies() {
        return null;
    }

    @Transient
    @XmlElement(name = &quot;FieldAppearance&quot;)
    public FieldAppearance getFieldAppearance(ValueSet valueSet){
        return null;
    }

                 ............

    @Transient
    @XmlElement(name = &quot;sensitive&quot;)
    /\*\*  If true, field will be encrypted in JSon config \*\*/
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
new PlainText(SampleConstants.KEY\_NAME,&quot;CREATE\_RELEASE\_NAME&quot;,&quot;&quot;,&quot;block&quot;,false)
{
    @Override
    public List&lt;String&gt; getStyleDependencies() {
        return Arrays.asList(new String[]{SampleConstants.KEY\_CREATE\_RELEASE});
    }

    @Override
    public FieldAppearance getFieldAppearance(ValueSet values) {
        return getCreateReleaseFieldsAppearance(values);
    }
}
```

_Figure 6 - Style Dependencies_
![Style Dependencies](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_6_style_dependencies.png)


The code in the Sample connector works as follows:
First, the code overrides the method `getStyleDependencies()` and defines a checkbox field called &quot;IS\_CREATE\_RELEASE&quot; field which other fields (in the green frame) style depends on. 
Meanwhile, the class `FieldAppearance` is provided in the `getFieldAppearance()` method. 
- The first parameter of 'FieldAppearance' is the DIV classes that can be added to this field. 
- The second parameter represents DIV classes that can be removed from this field. 
`FieldAppearance` supports multiple classes separated with commas. Pay attention to the fact that PPM only supports DIV class &#39;.required&#39; and &#39;.disable&#39; for now. 
You can use your own customized class by adding them to common.css locatged in directory `{PPM\_HOME}\deploy\itg.war\integrationcenter\css`.

##### Example of implementing `DynamicalDropdown`

DynamicalDropdown defines drop-down list on pages, whose options can be fetched at the runtime dynamically or statically. It should be implemented by connector developers. The sample class below shows implementation of a drop-down list, whose options are retrieved by remote procedure call (RPC). The RPC is authenticated by user-input values of two other UIFs &quot;USERNAME&quot; and &quot;PASSWORD&quot;.

_Consider the following code snippet about the SampleEntityDropdown in SampleWorkPlanIntegration.java_

```
new SampleEntityDropdown(SampleConstants.KEY\_RELEASE,&quot;RELEASE&quot;,&quot;block&quot;,true){

    ......

    @Override
    public List&lt;String&gt; getDependencies(){
        return Arrays.asList(new String[]{SampleConstants.KEY\_USERNAME, SampleConstants.KEY\_PASSWORD});
    }

    public List&lt;DynamicalDropdown.Option&gt; getDynamicalOptions(ValueSet values) {
        if(!values.isAllSet(SampleConstants.KEY\_USERNAME) ||
                !values.isAllSet(SampleConstants.KEY\_PASSWORD)){
                return null;
        }

        /\* Remote Procedures Calls \*/

         /\* Get available projects, authenticated by valueOfUsername:valueOfPassword \*/
        List&lt;Option&gt; options = new ArrayList&lt;Option&gt;(5);
        options.add(new Option(&quot;releaseSample 1&quot;,&quot;Release Sample 922&quot;));
        options.add(new Option(&quot;releaseSample 2&quot;,&quot;Release Sample 932&quot;));
        options.add(new Option(&quot;releaseSample 3&quot;,&quot;Release Sample 940&quot;));
        options.add(new Option(&quot;releaseSample 4&quot;,&quot;Release Sample 941&quot;));

        /\* END-OF-Remote Procedures Calls \*/

        return options;
    }
}
```

_Figure 7 - Data Dependencies_
![Data Dependencies](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_7_data_dependencies.png)

