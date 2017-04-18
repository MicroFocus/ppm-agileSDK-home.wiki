# PPM Agile SDK Developer Guide

## Overview

PPM provides an Agile SDK to integrate with Agile tools. PPM Agile SDK is a set of Java interfaces and UI widgets (Text field, drop-down list, checkbox...), which define how 3rd-party applications can be integrated with HPE PPM. By using these interfaces and widgets, developers can create a connector for a 3rd-party application. This connector conveys the 3rd-party application data to PPM through 3rd-party application&#39;s APIs. PPM provides development rules for connector developers.

This tutorial leads you step by step through the development of a sample connector using PPM Agile SDK.

## What is PPM Agile SDK

By using the Agile SDK, PPM can be integrated with any agile management tool by using a connector. You can create a new connector for an agile tool by implementing the Agile SDK, available in Java language.

_Figure 1 - Relationship between PPM and Agile Tools_
![Relationship between PPM and Agile Tools](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_1_relationship_between_PPM_and_agile_tools.png)

## Supported Use Cases

### Work plan integration

You can map a PPM work plan task to an agile tool entity (Release, Project, Sprint, etc). Its sub-entities will appear in the PPM work plan as sub-tasks. 

Data synchronization from the agile tool can be schdeduled at fixed interval using the PPM "_External Work Plan Sync Service_" background service, or triggered manually by clicking on the agile tool icon in the PPM work plan (only available in the work plan _Quick View_).

### Timesheet integration

You can import daily effort from Agile tool to PPM timesheets. This will save users' time by avoiding double-entry, and increase the timesheets adoption and data quality. 

We still expect users to edit the time once imported into the PPM timesheets for ensuring compliance policies, so there is no way to automate synchronization of timesheet information from agile tools. This is a manual sync that has to be triggered from the timesheet entry page.


[\[_Next: Getting Started_\]](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/Getting_Started)
