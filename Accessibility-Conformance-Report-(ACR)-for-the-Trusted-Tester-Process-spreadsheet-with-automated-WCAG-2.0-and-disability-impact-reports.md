## Assets
* [Google sheets](https://docs.google.com/spreadsheets/d/1dz61g4HbJSNBTSusgkvMirI2ZYF_ERclQ-X3DTZYFDo/edit?usp=sharing)
* Excel - coming soon!

## How to use this sheet
Simply enter your information into the Test results and Cover sheet tabs and the WCAG report and Disability impact score tab’s will be populated. Make sure to hide the TTID-FPC tab before exporting.

## Cover sheet
The information displayed here is borrowed from [Open-ACR](https://acreditor.section508.gov/) and [ACRT-master](https://github.com/Section508Coordinators/ACRT).
![cover sheet](https://github.com/trussworks/accessibility/assets/48488699/2ac0a49d-4fbe-47c5-af0e-a24244892fa8)

## Test results
This is where you'll record your results from the trusted tester process.
![test results](https://github.com/trussworks/accessibility/assets/48488699/af73f8db-9360-40f5-9dcf-03fc98b8365e)


## WCAG 2.0 Report
A report will be generated based on your input from the test results tab.

**Conformance Level column formula**
* First Check - It looks in the 'Test results' sheet to see if the value in column B of the 'WCAG report' sheet (on the same row as the formula) exists. If not, it outputs "-".
* Fail Condition - If there's a match, it then checks if any matched entries have "Fail" in column F of 'Test results'. If any do, it outputs "Fail".
* Other Conditions - If no "Fail", it checks for "Does Not Apply" or "Not Tested" in column F. It outputs these statuses if they are found.
* Final Decision - If none of these conditions are met, it checks if the matched entries in column F are all empty. If so, it returns "-". Otherwise, it returns "Pass".

**Standard/Guideline column formula**
1.  Main Action: It tries to create a list of items from column E of the 'Test results' sheet. But not just any items—it's looking for specific ones that meet two criteria. 
1. Criteria for Selection: The value in column B of the 'Test results' sheet must match the value in cell A3 of the 'WCAG Report' sheet. Also, the corresponding value in column F of the 'Test results' sheet must be "Fail".
1. How It Presents the Results: If it finds any items that meet both criteria, it puts them together in a list, separated by ", " (a comma followed by a space).
1. Handling Errors: If there's an issue (like no items meet the criteria, or there's an error with the formula's setup), instead of showing an error message, it simply shows an empty text ("").
![WCAG report](https://github.com/trussworks/accessibility/assets/48488699/80bac860-1268-422b-b95e-339b992dd43c)


## Disability Impact Score
The disability impact score is calculated based on your input on the Test results tab. The method used to calculate the score is borrowed from [ACRT-master](https://github.com/Section508Coordinators/ACRT).

**Risk score column formula**

This formula checks two things the tab named 'TTID-FPC': 
1. Where things match: It looks in column G to find cells that match a specific value mentioned in column D on the same row where you're using this formula. 
1. Counting "Fails": Among those matches, it counts how many are labeled as "Fail" in column A.

![Disability impact report](https://github.com/trussworks/accessibility/assets/48488699/f4f9a3fe-6e01-4a27-83c6-fd48924a79f6)

## TTID-FPC
Used for calculations. Do not edit. Hide before exporting
![TTID-FPC](https://github.com/trussworks/accessibility/assets/48488699/aab5e44c-1e7d-4357-8fea-07e3dffd1d28)
