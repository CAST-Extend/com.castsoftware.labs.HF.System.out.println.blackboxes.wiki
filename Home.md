Welcome to the com.castsoftware.labs.HF.System.out.println.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file redefining stringFormat methods used in **CWE-134: Avoid uncontrolled format string**.

<a name="situation"></a>
# In what situation should you install this extension?
When you want to enable Dataflow analysis for a JEE application with AIP 8.3.3 to 8.3.9.    
Fix is planned in AIp 8.3.10 (for internal CAST users, watch issue SCRAIP-34099).

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3 till 8.3.14.     
**Starting from 8.3.15** this extension should not be used anymore (configuration fixed in AIP predefined methods).    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`rt.jar`** has been loaded correctly as follow:              

2018-12-11 12:38:43,142 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.HF.System.out.println.blackboxes.1.0.1\configuration\blackboxes\Java.io.PrintStream.blackbox.xml
2018-12-11 12:38:43,150 INFO  CastIL.Blackboxes.BlackBoxHelper Validate Validating rt.jar
2018-12-11 12:38:43,151 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]String.format([cast#lib]!!0)
2018-12-11 12:38:43,152 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]String.format([cast#lib]!!0)
2018-12-11 12:38:43,648 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]String.format([cast#lib]!!0)
2018-12-11 12:38:43,651 INFO  SecurityAnalyzer.FlawAnalysisEnvironment LoadBlackboxesForApplication Read bytecode blackboxes in DataFlowRunner



<a name="expect"></a>
# What results can you expect?

No more false positive for the rule CWE-134: Avoid uncontrolled format string

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- The wrong tagging has been fixed in 8.3.15 (do not install this extension any more)     

## Release Notes

## Version 1.0.1 Release Notes
* Initial publication



