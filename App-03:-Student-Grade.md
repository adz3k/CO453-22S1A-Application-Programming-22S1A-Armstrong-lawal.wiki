APP 03: Student Grade

Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade. The application will then be able to calculate simple statistics and also calculate and display a student grade profile.

Basic Features
Output and display an application heading
Input a single mark for each of at least 10 students
Display a list of the students together with their mark and their grade
Advanced Features
Calculate and display the mean mark, the minimum mark and the maximum mark
Calculate and display a grade profile (the percentage of students obtaining each grade)



Mark Range	Grade	Classification
70-100	A	First Class
60-69	B	Upper Second Class
50-59	C	Lower Second Class
40-49	D	Third Class
0-39	F	Fail
Design

UML: Use Case Diagram


![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/e767cf75-e863-4339-b9b1-e17783eaa956)



UML: Class Diagram


![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/b8ee9299-06eb-405b-8ee7-75054abaddce)




Display stats

![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/9849bd0d-4fb1-4ef0-b596-509a0f7a11fa)

Display Grade Profile

![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/0472e7ff-72e7-4b31-adf8-a32b5938061f)

Display Grades

![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/10b26282-0d59-4fd2-b93e-1082bf7aa41b)


BlackBox Testing

<html>
<body>
<!--StartFragment--><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Black Box</h3>

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | First Class | marks = 100 | A | A | Results as expected
02 | Upper Second | marks = 60 | B | B| Results as expected
03 | First Class | marks = 75 | B | B | Results as expected
04 | Lower Second |marks = 50| C | C | Results as expected
05 | Third Class | marks = 43  | D | D | Results as expected
06 | Third Class | marks = 40 | D | D | Results as expected
07 | Fail | marks = 20 | F | F | Results as expected
08 | First Class | marks = 80 | A | A | Results as expected
09 | Fail | marks = 10 | F | F | Results as expected
10 | Fail | marks = 0 | F | F | Results as expected


proof of the Blackbox testing
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/f809d912-855d-453b-97cd-d1b12f7dc6d0)



<!--EndFragment-->
</body>
</html>

Evaluation
1. Improvement I should add a code so that the the marks should all show the percentage sign.
2. Improvement I didn't have enough time to add a code that displayed who got the highest grade and the lowest grade and the percentage.
3. Limitation The application currently runs once and terminates after either inputting or outputting marks. There's no option for continuous interaction, making it less user-friendly for multiple interactions.
4. I need to add a code that allows the user to restart the app when done 
5. limitation my code needs a feature prompts the user to input a valid number between 0-100 when they input an invalid number outside those numbers
