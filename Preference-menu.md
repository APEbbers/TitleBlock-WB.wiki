## Preference page in FreeCAD
![image](https://github.com/APEbbers/TechDrawTitleBlockUtility/assets/10145631/a31503d1-f5cd-4704-a19f-557b34901071)

1. Tabpage with settings for the TitleBlock WorkBench
2. Tabpage with settings for the use of an external file (Excel workbook)
3. Tabpage for settings for the TechDraw Workbench
4. Checkbox to enable debug mode

## Titleblock Workbench
![image](https://github.com/APEbbers/TechDrawTitleBlockUtility/assets/10145631/cc3f1564-930b-42d8-901e-9b999506e613)

1. You can use the filename of your document as drawing title.
   When checked, the name of your document will be mapped with a given property to the spreadsheet.
   Enter the name of the property in the input box.

2. When the titleblock do have property fields for these values, you can map these values to the spreadsheet.
   For every value that you want to map, enter the name of the property you want the value mapped to.

3. Not all drawing titleblocks have mentioned the units of your documents or the total number of pages in your document.
   Optional you can store these values in the spreadsheet. Check the values that you want to store.

## External source
![image](https://github.com/APEbbers/TitleBlock_Workbench/assets/10145631/2f96334a-051f-4f0f-a762-a57bfee093a0)

1. You can use an external source to import data into a spreadsheet.
   When checked, do the following:
     1. Select an excel workbook from which you want the data from or export the data to.
     1. Enter the name of the worksheet you want to import data from or export the data to.
     2. Enter the start cell. This is the top left cell of the table with the data.
   Optionally you fill the titleblock when importing the data to the spreadsheet. To enable this checkbox (1a).

2. You can import the settings from the excel workbook. When checked, do the following:
     1. Enter the name of the worksheet you want to import settings from.
     2. Enter the start cell. This is the top left cell of the table with the settings.

## TechDraw Workbench
![image](https://github.com/APEbbers/TitleBlock_Workbench/assets/10145631/5848cae7-7edb-41ef-85d4-59d2babef21e)

1. You can add a toolbar to the TechDraw Workbench. This toolbar will contains two controls. One to fill the titleblocks in our TechDraw pages.
   The second one to import data to the spreadsheet. This button will change depending of the use of external source is enabled or not.

2. There are example templates for drawings present with this workbench. 
   When checked, the default template folder of the TechDraw Workbench will be set to the folder with these example templates.
   Secondly select a default template. The default template of the TechDraw Workbench will be set to the chosen example template.

## Developer mode
![image](https://github.com/APEbbers/TitleBlock_Workbench/assets/10145631/85da87ae-f4ac-43bd-a8a2-7bbf44534a6f)

You can enable the Developer mode. When checked, extra information will be shown in the report view of FreeCAD.



