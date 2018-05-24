# PPM Agile SDK REST API Reference

If you need to add connector instances or create work plan task mapping to your PPM environment in an automated way (for example when a new release is created in an agile tool), you should use the following REST APIs.

These APIs are documented since PPM 9.42 in the "_Integrations_" section of the **PPM Interactive REST API Help** available through the **Help** menu or directly at _`<BASE_URL>/itg/web/swagger/index.jsp`_ 

### Connector

#### 1. Get all available connectors

*GET /itg/rest2/integration/connector*

	var response = [{
	    "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
	    "driverConfigurationFields": [{
	        "defaultValue": "https://agilemanager-int.saas.hp.com",
	        "displayType": "PlainText",
	        "labelKey": "BASE_URL",
	        "name": "baseURL",
	        "required": true
	    }, {
	        "defaultValue": "",
	        "displayType": "PlainText",
	        "labelKey": "PROXY_HOST",
	        "name": "proxyHost",
	        "required": false
	    }, {
	        "defaultValue": "",
	        "displayType": "PlainText",
	        "labelKey": "PROXY_PORT",
	        "name": "proxyPort",
	        "required": false
	    }],
	    "targetApplication": "HPE Agile Manager",
	    "targetApplicationIcon": "data:image/png;base64,iVBORw0KGgoAAAAN...",
	    "targetApplicationVersion": "2.0"
	}, {...}]

-----

### Workspace

#### 1. Get all workspaces

*GET /itg/rest2/integration/workspace*

	var response = [{
	    "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
	    "id": "68075f36-5949-420a-8157-d2d16207b6c8",
	    "name": "HPE AGM 001",
	    "refCount": 0,
	    "syncInterval": 1,
	    "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com\"...}"
	}, {...}]


#### 2. Create a new workspace

*POST /itg/rest2/integration/workspace*

	var request = {
	    "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
	    "name": "HPE AGM 001",
	    "refCount": 0,
	    "syncInterval": 1,
	    "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com\"...}"
	}
	
	var response = {
	    "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
	    "id": "68075f36-5949-420a-8157-d2d16207b6c8",
	    "name": "HPE AGM 001",
	    "refCount": 0,
	    "syncInterval": 1,
	    "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com...}"
	}


#### 3. Update an existing workspace

*PUT /itg/rest2/integration/workspace*

	var request = {
	    "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
	    "id": "68075f36-5949-420a-8157-d2d16207b6c8",
	    "name": "HP AGM 001",
	    "refCount": 0,
	    "syncInterval": 7,
	    "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com\"...}"
	}
	
	var response = {
	    "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
	    "id": "68075f36-5949-420a-8157-d2d16207b6c8",
	    "name": "HPE AGM 001",
	    "refCount": 0,
	    "syncInterval": 7,
	    "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com\"...}"
	}


#### 4. Delete an existing workspace

*DELETE /itg/rest2/integration/workspace/{WORKSPACE_ID}*

-----

### WorkPlan Mapping

#### 1. Get Task Mapping by TASK_ID

*GET /itg/rest2/integration/workplan/mapping/task/{TASK_ID}*

    var response = {
        "configDisplayJson": "{\"workspace\":{\"label\":\"Workspace\",\"text\":\"test2...}",
        "configJson": "{\"username\":\"lu.chen3@hp.com\",\"passw...}",
        "id": "903acd8646cc33ba0146ccdc35a90006",
        "taskId": 1100037,
        "workspace": {
            "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com...}",
            "connector": {
                "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
                "driverConfigurationFields": [{
                    "defaultValue": "https://agilemanager-int.saas.hp.com",
                    "displayType": "PlainText",
                    "labelKey": "BASE_URL",
                    "name": "baseURL",
                    "required": true
                }, {
                    "defaultValue": "",
                    "displayType": "PlainText",
                    "labelKey": "PROXY_HOST",
                    "name": "proxyHost",
                    "required": false
                }, {
                    "defaultValue": "",
                    "displayType": "PlainText",
                    "labelKey": "PROXY_PORT",
                    "name": "proxyPort",
                    "required": false
                }],
                "targetApplication": "HPE Aglie Manager",
                "targetApplicationIcon": "data:image/png;base64,iVBORw0KGgoAAAAN...",
                "targetApplicationVersion": "1.0"
            },
            "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
            "id": "68075f36-5949-420a-8157-d2d16207b6c8",
            "name": "AGM 001",
            "refCount": 0,
            "syncInterval": 1
        }
    }


#### 2. Create Task Mapping

*POST /itg/rest2/integration/workplan/mapping*

    var request = {
        "configDisplayJson": "{\"workspace\":{\"label\":\"Workspace\",\"text\":\"test2...}",
        "configJson": "{\"username\":\"lu.chen3@hp.com\",\"passw...}",
        "taskId": 1100037,
        "workspace": {
            "id":"68075f36-5949-420a-8157-d2d16207b6c8"
        }
    }
    
    var response = {
        "configDisplayJson": "{\"workspace\":{\"label\":\"Workspace\",\"text\":\"test2...}",
        "configJson": "{\"username\":\"lu.chen3@hp.com\",\"passw...}",
        "id": "903acd8646cc33ba0146ccdc35a90006",
        "taskId": 1100037,
        "workspace": {
            "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com...}",
            "connector": {
                "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
                "driverConfigurationFields": [{
                    "defaultValue": "https://agilemanager-int.saas.hp.com",
                    "displayType": "PlainText",
                    "labelKey": "BASE_URL",
                    "name": "baseURL",
                    "required": true
                }, {
                    "defaultValue": "",
                    "displayType": "PlainText",
                    "labelKey": "PROXY_HOST",
                    "name": "proxyHost",
                    "required": false
                }, {
                    "defaultValue": "",
                    "displayType": "PlainText",
                    "labelKey": "PROXY_PORT",
                    "name": "proxyPort",
                    "required": false
                }],
                "targetApplication": "HPE Aglie Manager",
                "targetApplicationIcon": "data:image/png;base64,iVBORw0KGgoAAAAN...",
                "targetApplicationVersion": "1.0"
            },
            "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
            "id": "68075f36-5949-420a-8157-d2d16207b6c8",
            "name": "AGM 001",
            "refCount": 0,
            "syncInterval": 1
        }
    }


#### 3. Delete Task Mapping  ( All synced sub-tasks will be deleted )

*DELETE /itg/rest2/integration/workplan/mapping/task/{TASK_ID}*

*DELETE /itg/rest2/integration/workplan/mapping/{MAPPING_ID}*


#### 4. Get all task mapping of specified WORKPLAN_ID

*GET /itg/rest2/integration/workplan/mapping/wp/{WORKPLAN_ID}*

    var response = [{
        "configDisplayJson": "{\"workspace\":{\"label\":\"Workspace\",\"text\":\"test2...}",
        "configJson": "{\"username\":\"lu.chen3@hp.com\",\"passw...}",
        "id": "903acd8646cc33ba0146ccdc35a90006",
        "taskId": 1100037,
        "workspace": {
            "configJson": "{\"baseURL\":\"https://agilemanager-int.saas.hp.com...}",
            "connector": {
                "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
                "driverConfigurationFields": [{
                    "defaultValue": "https://agilemanager-int.saas.hp.com",
                    "displayType": "PlainText",
                    "labelKey": "BASE_URL",
                    "name": "baseURL",
                    "required": true
                }, {
                    "defaultValue": "",
                    "displayType": "PlainText",
                    "labelKey": "PROXY_HOST",
                    "name": "proxyHost",
                    "required": false
                }, {
                    "defaultValue": "",
                    "displayType": "PlainText",
                    "labelKey": "PROXY_PORT",
                    "name": "proxyPort",
                    "required": false
                }],
                "targetApplication": "HPE Aglie Manager",
                "targetApplicationIcon": "data:image/png;base64,iVBORw0KGgoAAAAN...",
                "targetApplicationVersion": "1.0"
            },
            "driverClass": "com.hp.ppm.integration.sass.agm.AGMIntegrationConnector",
            "id": "68075f36-5949-420a-8157-d2d16207b6c8",
            "name": "AGM 001",
            "refCount": 0,
            "syncInterval": 1
        }
    },{...}]


#### 5. Sync external data

*PUT /itg/rest2/integration/workplan/mapping/task/{TASK_ID}/sync*

*PUT /itg/rest2/integration/workplan/mapping/{MAPPING_ID}/sync*


-----

[\[_Back to PPM Agile SDK Wiki home_\]](https://github.com/MicroFocus/ppm-agileSDK-home/wiki)