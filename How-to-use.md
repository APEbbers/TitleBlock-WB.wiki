## Spreadsheet TitleBlock
The functions "Import data from titleblock" and "Import data from Excel" either create a spreadsheet named "TitleBlock" and fills this sprreadsheet with data from the titleblock in the _**first**_ page in your document. When there is already a spreadsheet named "TitleBlock", this will be updated instead.

The spreadsheet will look like:  
<img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/3bf0cded-7448-49e9-b958-e951d9361844 width="800">

There will be 5 columns:
1. **Property name**  
    The name of the editable field in your page
2. **Property value**  
    The corresponding value of the editable field in your page
3. **Increase value**  
    Do you want to increase the property value with every page? Enter a char. (for example "X"). 
4. **Factor**  
    Enter the number for how much the property value should increase. If left empty, this will be 1. (For example: When the property value in column 2 is 1. and you enter 10 as a factor, the values per page will be:
    - page 1: 1
    - page 2: 1+10 = 11
    - page 3: 1+20 = 21
    - etc.
5. **Remarks**  
    Here you can enter any comments or instructions. Most useful if you work with a excel file for multiple users.


## Single document with multiple pages  
   The use this workbench for a single document with multiple users is quite straightforward. The general steps are:
1. Create a page if you don't have done that already.
2. Click on the button "Import data from titleblock".  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/486f176e-6b7e-4ca1-ba7c-ad001269871c width="100">
3. a spreadsheet named "Titleblock" will be created if it doesn't already. Then the spreadsheet will be filled with all the editable text names and their values.
4. Enter values for all the properties that needs to be the same for every page. E.g. Project name, module name, author name, etc.
5. If you want to increase the sheet number, lookup the property name for your sheet number. (In the example drawings this is "Sheet"). Then:
   - Enter the number for the first page in the second column ("Property value")
   - Enter "X" in the third column ("Increase value")  
   - Enter the factor in the fourth column ("Factor") (For sheets this isprobably "1")
6. You can map the total number of sheets as well. Go to "Edit->Preferences" and select "TitleBlock WB". In the tabpage "TitleBlock" enter your property name in the field:  
    <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/1f3af827-450e-41dd-b461-98cfecdc0d73 width="300">  
   _Assumed that you don't have different templates with different names for the same properties, this has to be done only once!_
7. Click on the button "Populate titleblock". The titleblock in every page in your document will be updated with the data from the spreadsheet.  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/d5fecefe-32b4-4b7f-82d6-03d09bf4201b width="100">

## Multiple documents
If you have multiple documents, it can be easier to have one source with data for your pages that need to be the same for every document.
 The steps to be taken are:
1. Open a document and create a page if you don't have done that already.
2. Create a excel workbook in a location convenient for you.
3. Go to "Edit->Preferences"and select "TitleBlock WB". Then:  
   - In the tabpage "External source", select the excel file (1).
   - Enter the name for the worksheet (2)
   - Enter the topleft cell for the table with data (3)
   - Optionally populate the titleblock when importing the data from excel to the spreadsheet.
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/ce8fdb26-422f-4c99-9c68-b6f7bc9a6b3e width="300">  
4. Click on the button "Import data from titleblock"  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/db84547d-90c3-487b-9cdc-b0f854690e7e width="200">
5. A spreadsheet named "TitleBlock" will be created. Check the data, change if necessary. Empty the values for the properties that are page/document specific.  
6. Go to the menu "TitleBlock" and click on the button "Populate titleblock". The titleblock in every page in your document will be updated with the data from the spreadsheet.  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/d86d4182-6e8a-4317-bb5e-35d01df77565 width="100">
7. Enter the editable data for every page that is page specific. For example: Title, Roughness, Scale, etc.

Steps 4, 5, 6 and 7 have to be done for every document from now on.

## Multiple users
When working on a project with multiple users, this workbench can be used to ensure that every project member fills in the drawings with the same project data. The settings for this workbench can by synchronized for every project member as well.

### Administrator
1. Create a excel workbook in a shared location.
2. Open a document and create a page if you don't have done that already.
3. Go to "Edit->Preferences"and select "TitleBlock WB". Then:  
   - In the tab page "External source", select the excel file (1).
   - Enter the name for the worksheet for the data. (2) 
   - Enter the top left cell for the table with data (3)
   - Optionally populate the titleblock when importing the data from excel to the spreadsheet.
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/ce8fdb26-422f-4c99-9c68-b6f7bc9a6b3e width="300">
4. Click on the button "Import data from titleblock"  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/98694c11-5bd8-4199-873f-e1d25ad69238 width="100">
5. Check the data, change if necessary. Empty the values for the properties that are page/document specific.
6. Go to "TitleBlock->Excel functions" and click "Export data". A "saveas" dialog will appear. Select the excel sheet. (You can also enter a new name.)
   The Excel workbook will be overwritten. If "Import workbench settings from external source" is checked under preferences, the settings will be imported as well. The preferences will be updated when a new workbook is created.
7. Set all the settings like system properties to be mapped or included. (If not done already)
8. Check "Import settings from external source". Then:
   - Enter the name for the worksheet for the settings. (1) 
   - Enter the top left cell for the table with data (2)
9. Click "Apply" on the preference menu and close the menu.
10.Go to "TitleBlock->Settings" and click "Export settings". A dialog will appear where you can fill in the name of the worksheet for the settings.
   The name set in the preferences is already filled in. Click "Ok". A second dialog will appear where you can fill in the top left cell for the table with the settings. The value entered in the preference menu is already filled in. Press "Ok".
   An excel sheet with the settings will be created in the same workbook where the titleblock data is stored. If the excel sheet already exists, it will be updated.

### Users
1. Open a document and create a page if you don't have done that already.
2. Click on "Import data from Excel"  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/512b808b-3557-4e18-86f8-c60902f87c71 width="100">
3. Click on the button "Populate titleblock". The titleblock in every page in your document will be updated with the data from the spreadsheet.  
   <img src=!https://github.com/APEbbers/TitleBlock-WB/assets/10145631/1079cd68-9613-4319-b76a-5280bdd81577 width="100">
4. Enter the editable data for every page that is page specific. For example: Title, Roughness, Scale, etc.

**Important note: After changing settings in the preference menu, restart FreeCAD!**