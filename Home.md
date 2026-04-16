Welcome to the com.castsoftware.uc.dmsii wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links](#links)
   - [Sample graphical view in Enlighten](#graphical)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support, for **DMSII** (a Network-oriented database in Unisys environment).  
It modelize the main artifacts of this participating DB.  

<a name="situation"></a>
# In what situation should you install this extension?
When your ALGOL or COBOL application use DMSII as the participating database.
You want links from these programs to the database artifacts.  
This extension will analyze .das source files.  

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with all AIP versions 8.3.x  
# DMSII versions compatibility

This extension is compatible with all known versions versions of **A Series DMSII** Data and Structure Definition Language (DASDL).  
DMSII (Data Management System II) has been developed by Burroughs, which later merged into Unisys.
Runs exclusively on the Unisys MCP platform (the ClearPath MCP line, formerly Burroughs mainframes)
It is the native database management system for that environment.
It uses its own data definition language (DASDL) and is tightly integrated with the MCP operating system and COBOL/ALGOL environments

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated to the normal process of a Universal analysis.  


<a name="operation"></a>
# Operation instructions
## Source preparation and analysis configuration instructions

Deliver your ALGOL, COBOL or FORTRAN source code as normal.  
There is no preprocessor required for .das files (DMSII DASDL source file).  
  
Create manually an Analysis Unit for **language DMSII** and select the **root** of source code in **Deploy folder**.  

## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save DMSII objects in the Analysis Service.  
  * This task produces a log file, important to check.             

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed                

* Check Analysis Unit content
  * Check at least that the AU content has a reasonable number of DMSII Data Set objects.   
- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.

<a name="expect"></a>
# What results can you expect?

Custom DMSII objects will be created in Analysis Service as follow:
## List of custom objects
| ID          | Custom object type    | 
| ------------|:----------------------|
| 2112005     | DMSII Data Set        |
| 2112006     | DMSII Direct Data Set |


<a name="links"></a>
## List of links
The following links are created when this extension is used with the COBOL source files analyzed with the Mainframe Analyzers.   

| link type       | Caller type     | Callee type     | Detection pattern                                               | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| accessLink        | CAST_COBOL_SavedProgram   |  DMSIIDataSet,DMSIIDirectDataSet  | 01 DATASET NAME           |
| accessLink        | CAST_COBOL_SavedProgram   |  DMSIIDb| DB DATABASE NAME           |
| accessWriteLink| CAST_COBOL_SavedProgram   |  DMSIIDb| OPEN UPDATE           |
| accessReadLink| CAST_COBOL_SavedProgram   |  DMSIIDb| OPEN INQUIRY          |
| accessWriteLink| CAST_COBOL_SavedProgram   |  DMSIIDb| OPEN INQUIRY          |
| accessWriteLink| CAST_COBOL_SavedProgram   |  DMSIIDataSet,DMSIIDirectDataSet| STORE DATASET          |
| useDeleteLink| CAST_COBOL_SavedProgram   | DMSIIDataSet,DMSIIDirectDataSet| DELETE DATASET, REMOVE DATASET          |
| accessCloseLink| CAST_COBOL_SavedProgram   |  DMSIIDb| CLOSE DATABASE          |
| accessReadLink| CAST_COBOL_SavedProgram   |  DMSIIDataSet,DMSIIDirectDataSet| FIND DATASET           |


## Sample graphical view in Enlighten

TOBE


<a name="rules"></a>
## List of quality rules
none at this time

<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
# Limitations and potential enhancements    
None

<a name="rn"></a>
# Release Notes
## Version 1.0.1
First internal version  

## Version 1.0.2
Packaging and documentation   
First published version  

## Version 1.0.3
Added support to Unisys Cobol with DMSII : links are created automatically.   


