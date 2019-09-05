## Request integration

If you want to integrate a PPM Request Type with an Agile Entity, there's some configuration required in the Request Type. The PPM Official documentation covers this in details (see for example the [configuration for integrating with ALM Octane entities](https://admhelp.microfocus.com/ppm/en/9.50/Help/Content/Integrations/MAC/RT-integration-Octane.htm) ). Here's the summary of what needs to be done:
- The request type must be enabled
- The request header type must include the "_Agile Integration Info_" field group
- The request type workflow must include a worfklow execution step with the special command `ksc_create_agile_requirement '[REQ.REQUEST_ID]'`
- Admin must have added at least one field mapping to an Agile Connector for this Request Type (in the "Request Mapping" tab of the connector Configuration page).
- When users submit requests of the request type, they must select the desired connector, agile project & entity type in the "Agile Integration Info" field group.

### RequestIntegration

There are 6 abstract methods to implement in this class:

- 3 Methods to retrieve metadata on the Entities & Fields available to map in the Agile tool. These methods are only invoked when the admin does the Mapping configuration on the Connector Configuration screen (in tab "Request Mapping"):
  - `getAgileEntitiesInfo(...)`: Returns the name and ID of the Entities types that can be synched. The list can depend on the Agile Project passed in parameter.
  - `getAgileEntityFieldsInfo(...)`: Returns all the fields of the agile entity that can be mapped to PPM fields. Note that the type is just an arbitrary string that gets shown to the admin in the mapping screen to help them understand the nature of the field. We do not do any type of enforcement on it, it's the responsibilty of the connector to properly handle it in future entity sync operations. If the field is a dropDown/ACL list field, keep the attribute <listType> of this field true. If both of Agile tool and PPM field are dropDown/ACL list field, getAgileEntityFieldsValueList(...) is invoked to get detail fields meta data to setup mapping relationship between PPM field value and Agile field value.
  - `getAgileEntityFieldsValueList(...)`: Returns all the detail fields meta data which belongs to the specific agile entity field. The attribute <listType> for this field must be true. 

- 4 Methods that are used during the Request Sync operations to retrieve/create/update the Agile entity:
  - `createEntity(...)`
  - `updateEntity(...)`
  - `getEntity(...)` to retrieve a single entity from the Agile tool.
  - `getEntities(...)` to retrieve all agile entities in a passed set of IDs updated after a specific date passed in Parameter. This method is used in order to improve performance and only retrieve the entities from the agile tool that have been modified. This implies that the Agile Tool has an API that allows you to filter issues based on last modification date; if that is not the case, you can simply return all agile entities with the requested IDs passed as a parameter.
  
In addition, there's one method that you can override if you want do some special processing when a request mapped to an agile entity is deleted in PPM (`#postDeleteRequest(...)`). The default implementation of this method does nothing.

More information is available in the [Javadoc](https://htmlpreview.github.io/?https://github.com/MicroFocus/ppm-agileSDK-home/master/docs/com/ppm/integration/agilesdk/dm/RequestIntegration.html).

[\[_Next: KPI Import Integration_\]](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Sample_KPI_Import)