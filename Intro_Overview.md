# PPM Agile SDK Developer Guide

## Overview

PPM provides an Agile SDK to integrate with Agile tools. PPM Agile SDK is a set of Java interfaces and UI widgets (Text field, drop-down list, checkbox...), which define how 3rd-party applications can be integrated with HPE PPM. By using these interfaces and widgets, developers can create a connector for a 3rd-party application. This connector conveys the 3rd-party application data to PPM through 3rd-party application&#39;s APIs. PPM provides development rules for connector developers.

This tutorial leads you step by step through the development of a sample connector using PPM Agile SDK.

## What is PPM Agile SDK

By using the Agile SDK, PPM can be integrated with any agile management tool by using a connector. You can create a new connector for an agile tool by implementing the Agile SDK, available in Java language.

_Figure 1 - Relationship between PPM and Agile Tools_
![Relationship between PPM and Agile Tools](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/pictures/figure_1_relationship_between_PPM_and_agile_tools.png)

## Supported Use Cases

### Work plan integration

You can map a PPM work plan task to an agile tool entity (Release, Project, Sprint, Epic, etc). Its sub-entities will appear in the PPM work plan as sub-tasks.

This allows Project Managers to get visibility into the execution of their agile Projects while still managing the project in PPM. This is especially useful for 'Hybrid' (or 'Bi-Modal') projects where only part of the project is done using agile methodology, and some other parts of the project is still managed using a work plan based approach.

Data synchronization from the agile tool can be scheduled at fixed intervals using the PPM "_External Work Plan Sync Service_" background service, or triggered manually by clicking on the agile tool icon in the PPM work plan (only available in the work plan _Quick View_).


### Timesheet integration

You can import daily effort from Agile tool to PPM timesheets. This will save users' time by avoiding double-entry, and increase the timesheets adoption and data quality. 

We still expect users to edit the time once imported into the PPM timesheets for ensuring compliance policies, so there is no way to automate synchronization of timesheet information from agile tools. This is a manual sync that has to be triggered from the timesheet entry page.

Since PPM 9.50, it is possible to relate any imported timesheet line with a PPM Project or Task. This "matching" can be automated if there's no ambiguity as to which PPM Project or Task the imported timesheet line relates to. You can also merge the effort from multiple imported timesheet lines into a single PPM Work Item line. 


### Portfolio Epics

Since PPM 9.42, Portfolio Managers can create Portfolio Epics directly in the PPM Portfolios. These Portfolio Epics are intended for very large Epics, possibly spanning across multiple teams or multiple products. Through the Portfolio Epic integration, these PPM Epics can be pushed to the agile tool for execution. The connector will create an Epic in the agile tool with the same name as in PPM, and PPM will later regularly sync the progress of the epics (in story points) from the agile tool back into PPM for Portfolio Epic progress tracking.

It's possible to push one single PPM Portfolio Epic to multiple Agile Projects or even multiple agile tools. PPM will then sync the progress of the Epic from each of those places and aggregate it into a single Epic progress value.


### Agile Data Synchronization

Since PPM 9.42, we've introduced some new tables in the PPM database Schema, prefixed with AGILE_DATA_%. It is possible to use an Agile SDK connector to insert information from the agile tools into these PPM tables, and later use PPM Dashboard reporting to create portlets displaying agile information directly into PPM.

As of now the data structure of these tables is closely aligned with the ALM Octane Agile structure, and may not be a perfect match for every agile tool's data. For this reason, the built-in agile portlets and dashboard datasources leveraging these tables are only guaranteed to work with data coming from ALM Octane. For other Agile tools (such as JIRA), you may need to create your own datasources and portlets depending on your agile reporting needs.


### Request Integration

This feature was introduced in PPM 9.50 and allows to synchronize a PPM Request with an Agile entity (Story, Epic, Feature). You can decide to push the PPM Request to the Agile Entity at any point in your request workflow, and fields can be bi-directionally synched between PPM and the Agile tool.

For now, only fields of type 'Text' and 'User(s)' can be synchronized. 


### KPI Values Import

KPI management has been introduced in PPM 9.42. The value of these KPIs can be entered in the PPM UI, pushed through a PPM REST Service, or retrieved by an Agile SDK Connector that will pass them to PPM on a scheduled basis.

It's important to note that a connector can only insert values into existing KPIs, it cannot create KPIs by itself.

### User Integration

This feature was introduced in PPM 10.0.2. You can configure the mapping of roles of users in Agile with security group/product licenses in PPM in table "ppm_int_agile_user_sync", thus users with specific roles in Agile will be imported with PPM security groups or product licenses.

[\[_Next: Connectors Feature Matrix_\]](https://github.com/MicroFocus/ppm-agileSDK-home/wiki/Intro_Connectors_Feature_Matrix)

