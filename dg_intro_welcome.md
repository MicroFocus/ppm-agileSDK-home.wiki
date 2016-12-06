# PPM Integration Agile SDK Developer Guide

## Welcome to PPM Integration Agile SDK

PPM provides an Integration Agile SDK to integrate with Agile tools. PPM Agile SDK is a set of Java interfaces and UI widgets, which define how 3rd-party applications can be integrated with HPE PPM. By using these interfaces and widgets, developers can create a connector for a 3rd-party application. This connector conveys the 3rd-party application data to PPM through 3rd-party application&#39;s API. PPM provides development rules for connector developers.

This tutorial leads you step by step through the development of a connector using PPM Agile SDK.

## What is PPM Integration Agile SDK

With Integration Agile SDK, PPM Center can be integrated with many other agile management systems by using different connectors. You can create a new connector for an agile tool by implementing the SDK.

Figure 1 - Relationship between PPM and Agile Tools
![alt text](https://github.com/HPSoftware/ppm-agileSDK-home/wiki/pictures/figure_1_relationship_between_PPM_and_agile_tools.png "Relationship between PPM and Agile Tools")

Features highlights:

1. UI Widgets are used to store 3rd-party integration and configuration information.
2. You can map a PPM work plan task to a 3rd-party tool entity (Release, Project, Sprint, etc). Its sub-entities will appear in the PPM work plan as sub-tasks. 
3. Schedule a plan to synchronize external entities into PPM work plan tasks.
4. You can importing daily effort from 3rd-party Agile tool to PPM timesheets and avoid double-entry.
