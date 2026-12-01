# ai-usage-workshop-analysis
A Python-to-Power BI workflow demonstrating insights and data-driven suggestions on workshop topics for students and professionals

# Business Questions
* Which applications of AI should a workshop development team prioritize, and are there any patterns of different use cases between students and professionals?
* Which AI purposes are most common within each group/audience?
* Which group/audience report using more AI on a daily basis?
* Which AI tools are most commonly reported?
* How do productivity scores differ with daily AI use, and how much time do individuals report saving each week when using AI?

# Python-to-Power BI Workflow
1. Examining the source data using Python: I inspected the original 300 records and 19 variables in the JupyterLab environment. I inspected the data types, shape, missing values, and duplicate rows. 12 duplicate entries were removed.
2. Additional data cleaning steps: I standardized the AI tool names, such as the Chat GPT and ChatGPT. I also removed text units from the daily usage and weekly time-saved variables and verified their conversion to numbers. Complete records were kept across six selected variables (e.g., User Type, AI_Usage_Hours_Per_Day, AI_Tool, AI_Purpose, Productivity_Score, Time_Saved_Hours_Per_Week) after handling missing values. A final count of 236 records were yielded for a consistent sample across the report.
3. Binning the Daily Usage variable: I grouped daily AI use as under 1 hour, 1 to under 3 hours, and 3 or more hours and created the Daily_Usage_Band variable. I utilized the numeric daily hours to calculate the averages and plot individual responses. The report CSV file has one row per participant.
4. Building the Power BI dashboard: I imported the CSV file containing the preprocessed data into Power BI desktop, verified the numeric and text data types, and used a row index to plot individual responses. I then created DAX measures for participant counts, within-audience purpose shares, mean and median statistics for daily hours, median productivity score, and median weekly hours saved.
5. Adding slicers and increasing interactive features: Slicers have been added to filter by audience/group and daily usage and selecting a use-case bar to explore the different AI tools used. The feature to clear all slicers has been added as well to allow the reader to return to the overall, unfiltered dashboard.
<img width="694" height="389" alt="image" src="https://github.com/user-attachments/assets/d9c28a99-d396-4689-9df0-4113037c011a" />


# Findings and Workshop Recommendations
