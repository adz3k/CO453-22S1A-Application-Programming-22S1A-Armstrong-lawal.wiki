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
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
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19QTRrbf


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%203%20Conversion.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |  | |
| 02 | Feet to Miles | feet = 10560 | 2.0 |  | |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 |  | |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 |  | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 |  | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 |  | |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
