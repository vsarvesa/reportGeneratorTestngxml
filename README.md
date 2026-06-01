Prerequisites
***************
Java 21 must be installed on the system.
Ensure the TestNG XML file is available before launching the application.


Steps to Generate the HTML Report:
**************************************
Click Launch App to start the application.
The application opens an interface that prompts for:
Source File: Select the TestNG XML file.
Destination Folder: Choose the location where the HTML report will be generated.
After selecting both the source file and destination folder, click Create HTML Report.
The application processes the TestNG XML results and generates the HTML report in the selected destination folder.
Once report generation is complete, navigate to the destination folder and open the generated HTML file in a browser to view the report.

**************************************************************************************************
The generated HTML report provides a consolidated view of the test execution results, including:
**************************************************************************************************
Total Test Cases Executed
Passed Test Cases Count
Failed Test Cases Count
Skipped Test Cases Count
Pass Percentage
Execution Summary Dashboard
Common Failure Analysis

To simplify root-cause analysis, the report includes a Common Failure Analysis section.

When multiple test cases fail due to the same exception, error message, or failure reason, the report automatically groups them together and displays:

Common failure reason/error message
Number of impacted test cases
List of affected test cases

This feature helps identify recurring issues quickly, reducing the time required for failure triage and debugging.

Benefits
Provides a quick overview of test execution health.
Highlights overall test stability through pass percentage metrics.
Identifies recurring failures across multiple test cases.
Accelerates defect analysis and troubleshooting efforts.
Enables stakeholders to review execution results through an easy-to-read HTML dashboard.
