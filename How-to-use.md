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


## Multiple documents

## Multiple users