# AI Usage: Power BI Dashboard Analysis
A Python-to-Power BI workflow demonstrating insights and data-driven suggestions on workshop topics for students and professionals

## Business Questions
* Which applications of AI should a workshop development team prioritize, and are there any patterns of different use cases between students and professionals?
* Which AI purposes are most common within each group/audience?
* Which group/audience report using more AI on a daily basis?
* Which AI tools are most commonly reported?
* How do productivity scores differ with daily AI use, and how much time do individuals report saving each week when using AI?

## Python-to-Power BI Workflow
1. Examining the source data using Python: I inspected the original 300 records and 19 variables in the JupyterLab environment. I inspected the data types, shape, missing values, and duplicate rows. 12 duplicate entries were removed.
2. Additional data cleaning steps: I standardized the AI tool names, such as the Chat GPT and ChatGPT. I also removed text units from the daily usage and weekly time-saved variables and verified their conversion to numbers. Complete records were kept across six selected variables (e.g., User Type, AI_Usage_Hours_Per_Day, AI_Tool, AI_Purpose, Productivity_Score, Time_Saved_Hours_Per_Week) after handling missing values. A final count of 236 records were yielded for a consistent sample across the report.
3. Binning the Daily Usage variable: I grouped daily AI use as under 1 hour, 1 to under 3 hours, and 3 or more hours and created the Daily_Usage_Band variable. I utilized the numeric daily hours to calculate the averages and plot individual responses. The report CSV file has one row per participant.
4. Building the Power BI dashboard: I imported the CSV file containing the preprocessed data into Power BI desktop, verified the numeric and text data types, and used a row index to plot individual responses. I then created DAX measures for participant counts, within-audience purpose shares, mean and median statistics for daily hours, median productivity score, and median weekly hours saved.
5. Adding slicers and increasing interactive features: Slicers have been added to filter by audience/group and daily usage and selecting a use-case bar to explore the different AI tools used. The feature to clear all slicers has been added as well to allow the reader to return to the overall, unfiltered dashboard.
<img width="694" height="389" alt="image" src="https://github.com/user-attachments/assets/d9c28a99-d396-4689-9df0-4113037c011a" />


## Findings and Workshop Recommendations
In this sample, the most common AI use cases for professionals are coding, customer support, and writing. For students, the most common AI use cases are studying and writing. 
Students are reported to use AI slightly more on a daily basis, with the their average daily AI hours equaling 3.05 hours. Professionals, on the other hand, report using AI an average of 2.83 daily hours. It is important to note, however, that the median AI daily hours for both groups are 2 hours. Furthermore, the scatterplot demonstrates an extreme value of 23 daily AI hours for a professional individual. This is worth exploring with stakeholders and other collaborators as this value appears unlikely in a realistic scenario.
ChatGPT is reported as the most common AI tool used, followed by Google Gemini.
Individuals using AI 3 or more hours on a daily basis had higher median productivity scores. Professional individuals reported saving a median of 4.90 weekly hours, while students reported saving a median of 5.05 weekly hours.

Based on these findings, it is evident that AI can help increase productivity and save time in this sample of students and professionals. Hence, developing workshops to aid students and professionals in utilizing AI strategically can be beneficial for their development. Moreover, developing a shared workshop session that includes writing and coding topics, as these topics were the two most common use cases for both groups, can be helpful. For students, AI workshops can center around studying strategies and exercises, while for professionals these sessions can focus on customer-support techniques.

## Reproducing the Report
Download the source CSV file from Kaggle and place it in a filepath that can be read by the Jupyter notebook. Run the notebook in JupyterLab. The preprocessed file to be exported should contain 236 records. To refresh the Power BI report with the exported CSV file, click Transform data, and update the file path in the AI Usage Dashboard's query source step. Select Close & Apply.

The Power BI report is also available in this repository to download. The report starts with a User Guide on how to utilize the dashboard platform. Click on AI Usage Dashboard on the side bar of the user guide to view the dashboard.

## Data Source
Title: AI Usage and Impact on Students & Professionals
Published by: Eisha Tuz Zuhra
Source Website: Kaggle
License: CC0: Public Domain
