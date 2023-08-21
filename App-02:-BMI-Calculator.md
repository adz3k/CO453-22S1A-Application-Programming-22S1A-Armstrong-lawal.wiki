<html>
<body>
<!--StartFragment--><div class="markdown-body" style="box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; line-height: 1.5; overflow-wrap: break-word; color: rgb(31, 35, 40); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h1 style="box-sizing: border-box; font-size: 2em; margin-top: 0px !important; margin-right: 0px; margin-bottom: 16px; margin-left: 0px; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted));">App02: Body Mass Index Calculator</h1><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted));"><a id="user-content-description" class="anchor" aria-hidden="true" href="https://github.com/BNU-CO453/ConsoleApps15/wiki/App02-BMI-Calculator#description" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Description</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:</p><ol style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px;"><li style="box-sizing: border-box;">Children</li><li style="box-sizing: border-box; margin-top: 0.25em;">Pregnant women.</li><li style="box-sizing: border-box; margin-top: 0.25em;">Muscle Builders</li><li style="box-sizing: border-box; margin-top: 0.25em;">BAME: Black, Asian and other minority ethnic groups.</li></ol><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted));"><a id="user-content-basic-features-aprox-45" class="anchor" aria-hidden="true" href="https://github.com/BNU-CO453/ConsoleApps15/wiki/App02-BMI-Calculator#basic-features-aprox-45" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Basic Features (aprox. 45%)</h2><ol style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px;"><li style="box-sizing: border-box;">Output a heading and a introduction explaining the application</li><li style="box-sizing: border-box; margin-top: 0.25em;">Prompts the use to enter their weight and height.</li><li style="box-sizing: border-box; margin-top: 0.25em;">Calculates and displays their BMI value.<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 0px;"><li style="box-sizing: border-box;">BMI = (weight in kg) / (height in metres)<sup style="box-sizing: border-box; font-size: 12px; line-height: 0; position: relative; vertical-align: baseline; top: -0.5em;">2</sup></li></ul></li><li style="box-sizing: border-box; margin-top: 0.25em;">Outputs the WHO (World Health Organisation) weight status as illustrated below</li></ol>
Activity Diagram

WHO Weight Status | BMI kg/m2
-- | --
Underweight | < 18.50
Normal | 18.5 - 24.9
Overweight | 25.0 - 29.9
Obese Class I | 30.0 - 34.9
Obese Class II | 35.0 - 39.9
Obese Class III | >= 40.0
<html>
<body>
<!--StartFragment--><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Black Box</h3>

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Normal Weight | weight = 70 KG, height = 1.75 metres | BMI = 22.86 | BMI = 22.86 | Results as expected
02 | Normal Weight | weight = 10 stone, height = 5'5 feet | BMI = 23.52 | BMI = 23.52 | Results as expected
03 | Normal Weight | weight = 70 KG, height = 1.9 metres | BMI = 19.39 | BMI = 19.39 | Results as expected
04 | Under Weight | weight = 45 KG , height = 1.6 metres | BMI = 17.58| BMI = 17.58 | Results as expected
05 | Overweight (obese) | weight = 100 KG , height = 1.8 metres | BMI = 30.86  | BMI = 30.86  | Results as expected
06 |  Overweight | weight =  90 KG, height =  1.8 Metres | BMI = 27.78| BMI = 27.78 | Results as expected
07 |Severely Underweight | weight = 35 KG, height =  1.8 Metres | BMI = 10.80  | BMI = 10.80  | Results as expected
08 | Moderately Obese | weight = 85 KG, height = 1.7 metres | BMI = 29.41 | BMI = 29.41 | Results as expected
09 | Normal Weight | weight = 10 Stone, height = 5.5 Feet | BMI = 23.52 | BMI = 23.52| Results as expected
10 |Moderately Obese| weight = 18 Stone, height = 6 Feet| BMI = 34.72 | BMI = 34.72| Results as expected
11 |  Underweight | weight = 7 Stone, height = 5 Feet | BMI = 13.68 | BMI = 13.68 | Results as expected
12 | Overweight | weight = 16 Stone, height = 5.5 Feet | BMI =  30.72| BMI =  30.72 | Results as expected
13 | Severely Obese | weight = 20 Stone, height = 5.5 Feet | BMI = 48.36 | BMI = 48.36| Results as expected
14 | Severely Underweight | weight = 9 stone, height = 6 feet | BMI = 17.09 | BMI = 17.09 | Results as expected
15 | Normal Weight | weight = 10 stone, height = 6 feet | BMI = 18.99 | BMI = 18.99 | Results as expected
16 | Normal Weight | weight = 12 stone, height = 5.5 feet | BMI = 23.52  | BMI = 23.52  | Results as expected
17 | Overweight | weight = 14 stone, height = 6 feet | BMI = 26.58 | BMI = 26.58 | Results as expected
18 | Overweight | weight = 15 stone, height = 6 feet | BMI = 28.48 | BMI = 28.48 | Results as expected
19 | Obese  | weight = 16 stone, height = 6 feet | BMI = 30.38 | BMI = 30.38 | Results as expected
20 | Obese  | weight = 18 stone, height = 6 feet | BMI = 34.18 | BMI = 34.18 | Results as expected
21 | Moderately Obese | weight = 16 Stone, height = 5 feet | BMI = 39.32| BMI = 39.32 | Results as expected
22 |  Moderately Obese | weight = 21 stone, height = 6 feet | BMI = 39.87 | BMI = 39.87 | Results as expected
23 |  Moderately Obese | weight = 22 stone, height = 6 feet | BMI = 41.77 | BMI = 41.77 | Results as expected
24 | Moderately Obese | weight = 24 stone, height = 6 feet | BMI = 45.57 | BMI = 45.57 | Results as expected


<!--EndFragment-->
</body>
</html>
</body>
</html>

UML Activity Diagram
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/90cb3834-110d-46c6-9411-ab8c93ab5236)

UML Class Diagram
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/f0ed6633-3362-4da6-b6dc-5419e9667184)

5 Limitations improvements and extensions my app has.

1. Extension my app allows users to pick which units they would like to select from Kg, Stone ,Feet and Metres

2. Limited User Guidance: While it provides BMI categories, my application doesn't offer personalized guidance or actionable steps for users to improve their health based on their BMI classification.

3.I implemented the else if statement to my code even though it can get a bit messy it was the only one i decided to use because i found it easier than the rest.

4.Assumptions on User Age and Conditions: The application mentions that results may be inaccurate for individuals under 18, pregnant, or with specific conditions, but it doesn't provide detailed guidance on these scenarios. 


5.Responsive Design: Optimize the application's layout to ensure it works well across various screen sizes and devices, enhancing user experience I found 
it hard to be able to create it in a web format if sometime in the future in will learn the correct method and code to do it.


Sample Screenshot of my code working.
![image](https://github.com/adz3k/CO453-22S1A-Application-Programming-22S1A-Armstrong-lawal/assets/124911028/47e1d4ff-3111-4471-b920-a8126c5f90de)



