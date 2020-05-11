Welcome to the com.castsoftware.uc.AnalysisConfiguration wiki!

`Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.`
`The extension is published under GNU LGPL v3 open-source license`

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP Console compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to execute from CLI](#Bat)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Version](#VR)
- [Release Notes](#RN)

## **Introduction**

CAST AIP is a complete solution for measuring an application. It becomes very critical to ensure that the application is configured right, and the analysis results are complete. This kit is an effort to ensure that all the configurations are done right, and the analysis results are complete. This is focused on doing the maximum checks in the minimum time as it comes up as a package of results rather than individual doing the individual checks. 

This extension will produce an Excel document as output including the configuration, in separate sheets, for technologies used in the application as Java, .NET, Mainframe, and C/C++.

<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used when analyzing Java, .NET, Mainframe, or C/C++ applications when doing onboarding or re-scan, especially if using AIP Console.

<a name="AIPcompatibility"></a>
## AIP Console compatibility

This extension has been tested in AIP Console 1.14.x on AIP 8.3.x 

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   
 
<a name="Configuration"></a>
## Configuration instructions
Please see:

* [Download an extension](https://doc.castsoftware.com/display/EXTEND/Download+an+extension)
* [Install and extension](https://doc.castsoftware.com/display/EXTEND/Install+an+extension)

The latest release status of this [extension](https://extendng.castsoftware.com/#/extension?id=com.castsoftware.uc.analysisconfiguration&version=latest) can be seen when downloading it from the CAST Extend server.

<a name="Operation and Analysis"></a>
## Operation instructions
Once the extension is installed, no further configuration changes are required before you can package your source code and run an analysis. The process of packaging, delivering, and analyzing your source code does not change in any way:

* **Package and deliver** your application in the exact same way as you always have.
* **Analyze** your delivered application source code in AIP Console or CAST Management Studio in the exact same way as you always have - the extension will be executed automatically during analysis/snapshot generation.

<a name="Checks"></a>
###  Checks to be performed upon analysis

The extension will produce an Excel report as output. Validate that the report was generated.

* If using AIP Console, reports will be available in the Application Details page, under the
[Reports section.](https://doc.castsoftware.com/display/HOWTO/How-to+use+overview%2C+logs%2C+and+reports+in+AIP+Console#How-touseoverview,logs,andreportsinAIPConsole-Reportssection)

* If using CAST Management Studio, reports will be available in the [Execute](https://doc.castsoftware.com/display/DOC83/CMS+-+Execute+tab) tab of application in the **Reports and Logs** section. It contains a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension will produce an Excel document as output including the configuration, in separated sheets, for application technologies as Java, .NET, Mainframe, and C/C++.

The information provided for each technology is the following:

* **Java**: Configured analysis options for JEE analysis. See [JEE - Analysis configuration](https://doc.castsoftware.com/display/TECHNOS/JEE+-+Analysis+configuration#JEE-Analysisconfiguration-Technologyoptions) for more information.
  * Java Version
  * Hibernate Version
  * Struts Usage
  * Spring Usage
  * JSF Usage
  * EJB Usage
  * Java Archive Paths
  * Java Class Paths

* **.NET**: Configured analysis options for .NET analysis. See [.NET - Analysis configuration](https://doc.castsoftware.com/display/TECHNOS/.NET+-+Analysis+configuration#id-.NET-Analysisconfiguration-DefaultScripting) for more information.
  * .Net Scripting Language

* **C/C++**: Configured analysis options for C/C++ analysis. See [C and Cpp - Analysis configuration](https://doc.castsoftware.com/display/TECHNOS/C+and+Cpp+-+Analysis+configuration#CandCpp-Analysisconfiguration-Technologyoptions) for more information.
  * CPP Analyzer
  * GUI
  * STL Usage
  * C File Extns
  * CPP Analysis type
  * C/C++ Include path

* **Mainframe**: Configured analysis options for Mainframe analysis. See [Mainframe - Analysis configuration](https://doc.castsoftware.com/display/TECHNOS/Mainframe+-+Analysis+configuration) for more information.

<a name="Bat"></a>
## How to execute from CLI
If the extension has been installed after the execution of analysis/snapshot, it can be executed via CLI using an included BAT tool:

1. Edit the file **onboarding.bat** located in folder com.castsoftware.uc.AnalysisConfiguration in extension folder (named com.castsoftware.uc.AnalysisConfiguration.X.X.X, where X.X.X represents current installed version, typically located at %PROGRAMDATA%\CAST\CAST\Extensions)

2. Specify the following details:
    * **python_abs_path**: Path to python.exe, located under CAST AIP installation folder
    * **schema_prefix**: Prefix of the schema triplet used in the analysis/snapshot
    * **host**: Name of the host or IP address of CSS Server
    * **port**: Port number for CSS Server (2082 for CSS3)
    * **usr**: User to connect to CSS (typically operator)
    * **pwd**: Password to connect to CSS
    * **log_path**: Path to log folder. It can point to the Log folder located in the same path as the BAT file being edited.
    * **main.py**: Path to main.py program. It is located in the same folder as the BAT file being edited.

3. Save the file and execute it (using CMD or by double-clicking the file)

4. Generated reports will be located in the LISA folder (exact folder is shown in the output of the execution or in the log file in the line starting with "Report saved path")

<a name="KnownIssues"></a>
## Known issues
None reported yet. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
- Only Java, .NET, Mainframe, and C/C++ Technologies are covered

<a name="RN"></a>
##  Release Notes

<a name="VR"></a>
## Versions
### Version 1.0.0
- Initial publication
### Version 1.0.1
- Fixed the empty sheet generation issue

### Version 1.0.2
- Modified the checks
