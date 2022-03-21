

# 1. Database Name - Data locations

Working map:   G:\My Drive\PROJECTS\Wetlands\map\working_map\Wetlands_WorkingMap

Working gdb:  G:\My Drive\PROJECTS\Wetlands\map\working_map\Wetlands_WorkingMap\Wetlands_WorkingMap.gdb

*Before editing web data, transfer the data from the final GDB into the working GDB. 

Final map:   \\geology.utah.gov\geology\html\apps\mxd\wetlands\WetlandsAppUpdate  
As of July 7, not all mxd's have been republished from PRO yet. 

The mxd's for import are here: \\geology.utah.gov\geology\html\apps\mxd\wetlands

**Final gdb:** \\geology.utah.gov\geology\html\apps\mxd\wetlands\Utah_Wetland_Data.gdb and \\168.180.168.181\geology\html\apps\mxd\wetlands\WetlandsAppUpdate

 - the fc's have been projected into WKID 3857 for the web application

**Final downloadable geodatabase of landscape, project, and study data**
\geology.utah.gov\www\html\apps\wetlands\appfiles\Wetlands_Landscape_StudyResults.zip

# 2. Schema

Landscape Layers popup directions and schema: https://docs.google.com/spreadsheets/d/1zDJkZQA3YGEFaqqUdxCgjwvkCI7GL2Y8FJVin9t-OPw/edit#gid=0 
G:\Shared drives\UGS_Wetlands\Projects\LandscapeData\metricDescriptionAndPopups_20210517.xlsx

Database structure (including relationships):https://lucid.app/lucidchart/8682a837-2440-4097-88e6-c56b16aca41b/edit?invitationId=inv_d1579a00-5404-4d58-b652-a45efe2b3e32

Domains: None

Subtypes: None

Relationships: Relationship class in Wetland Condition layers - between "Wetland Assessment projects" and "Wetland Assessment Study Results" - They are related on the project field. One project in the "Wetland Assessment projects" to many study results in the "Wetland Assessment Study Results"


**HUC 8 and HUC 12 landscape layers, surface water fields: (i.e. fields that start with surface_water_...)**

The p-value and tau - round to three digits

slope - round to two




# 3. Permissions

The working map is only accessible by the Data Manager. The final map is accessible by the Data Services team. 


# 4. Workflow

Diane makes a github issue for new data or data changes. In the issue, she provides a location of the data. The data is usually replaced. The Data Manager checks the schema against the current data, edits the metadata for the new data year, and makes sure all decimal places are rounded to 2. The data is then overwritten on ArcGIS Server.  


# 5. Update schedule
Twice per year

# 6. Data services
https://github.com/UGS-GIO/wetlands/wiki/Data-Service-locations