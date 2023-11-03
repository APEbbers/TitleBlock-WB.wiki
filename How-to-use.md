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
    Enter the number for how much the property value should increase. If left empty, this will be 1. (E.g. When the property value in column 2 is 1. and you enter 10 as a factor, the values per page will be:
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
    <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/1f3af827-450e-41dd-b461-98cfecdc0d73 width="200">  
   _Assumed that you don't have different templates with different names for the same properties, this has to be done only once!_
7. Press the button "Populate titleblock". The titleblock in every page in your document will be updated with the data from the spreadsheet.  
   <img src=https://github.com/APEbbers/TitleBlock-WB/assets/10145631/d5fecefe-32b4-4b7f-82d6-03d09bf4201b width="100">



## Multiple documents

## Multiple users