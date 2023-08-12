# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram

![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/ecba6a97-5627-4c2c-87c6-3c3e088ee080)
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/790d6d6d-7339-4187-a238-a5db2359ea7e)


### Screen Shot 1 
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/2a8a9917-7b51-4a72-9726-aeaa5b4bcd12)

This is a screenshot showing my name

### Screen Shot 2
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/116f71f5-15ab-483d-bdb5-6a60f7e0714c)
This is a screenshot showing when the user inputs an invalid unit or number the programme prompts the user to choose again between the numbers 1-3 and continues the code from there

### Screen Shot 4
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/da5dbfea-4fd1-422e-b5b0-1d9fccc4f411)
this a screenshot of all the outstanding features working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |10560  |Results as expected |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | Results as expected|
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69 |Results as expected |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 |Results as expected |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | Results as expected|
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | Results as expected|
| 07 | Feet to Feet | feet = 1 | 1 | 1 | Results as expected |
| 08 | Metres to Metres | metres = 1 | 1 | 1 | Results as expected |
| 09 | Miles to Miles | miles = 1 | 1 | 1 | Results as expected |
| 10 | Feet to metres | feet = 20 | 6.096 | 6.096 | Results as expected |
| 11 | Metres to feet | metres = 10 | 32.80 | 32.80 | Results as expected |
| 12 | Miles to feet | miles = 3 | 15840 | 15840 | Results as expected |


### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation the application closes when you finish the getting the output I struggled to find a method that allows the code to give you an option to go back to the menu to start again.
2. Extension I added an extension that shows that you inputted the wrong input so it prompts you to enter the correct input between 1-3.
3. Limitation The code handles whole numbers fine, but if someone wants to convert something like 2.5 miles, it might not work well. 
4. Improvement my program displays full unit names like "Feet" and "Meters," which can be a bit long. Using shorter abbreviations like "ft" and "m" could make things easier to read which in the future I should learn and find a code method to implement this in the future.
5. Limitation my code can only convert between feet, meters, and miles. in the future I should add options to convert other units like kilometers or yards.
