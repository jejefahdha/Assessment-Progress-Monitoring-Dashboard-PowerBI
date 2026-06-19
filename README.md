# Assessment Progress Monitoring Dashboard using PowerBI

An interactive Power BI dashboard designed to monitor assessment progress through self-service analytics. The solution replaces repetitive manual reporting with dynamic visualizations, enabling stakeholders to track participation, completion status, and progress across assessment stages in a more efficient and scalable way.

# Dashboard Preview

<img width="2061" height="1177" alt="1" src="https://github.com/user-attachments/assets/3b5acae6-0e6e-4731-9b46-188f30fb2bd0" />
<img width="2055" height="1170" alt="2" src="https://github.com/user-attachments/assets/2a228b7d-166f-4fdd-abc3-cad5206a2b4b" />

# Business Problem

The Satu Data Awards assessment process was monitored through weekly manual reports. Progress updates required repetitive SQL data extraction and report preparation, resulting in:
- Time-consuming reporting processes
- Limited real-time visibility for stakeholders
- Dependence on analysts for routine progress updates
To address these challenges, I developed an interactive dashboard prototype that enables stakeholders to monitor assessment progress independently through self-service analytics. Although this version uses a static dataset, the dashboard was designed to integrate directly with the underlying SQL database for automated data refresh in future implementations.

# Project Objectives
- Develop an interactive dashboard for monitoring assessment progress.
- Reduce reliance on manual reporting.
- Support self-service analytics for stakeholders.
- Demonstrate a scalable reporting solution that can integrate with a live SQL database.

# My Role

Served as primary analyst responsible for designing and developing the dashboard solution.
Key responsibilities included:
- Extracting and preparing data from SQL based assessment system
- Defining business requirements and key performance metrics
- Building the data model in Power BI
- Developing DAX measures and interactive visualizations
- Translating reporting requirements into user friendly dashboards
- Designing dashboard layout and navigation
_Note: The assessment system and underlying database were developed and maintained by a separate team._

# Tech Stack
- **SQL** : Data extraction
- **Power Query** : Data cleaning and transformation
- **Power BI** : Data modeling and visualization
- **DAX** : Calculated measures and KPIs

# Project Workflow

**1. SQL Data Extraction**

Retrieved relevant data from the assessment system database using SQL queries (detailed in a separate SQL-focused project).

**2. Data Preparation**

Imported the extracted dataset into Power BI and performed initial preprocessing, including data type corrections and handling of missing or inconsistent values.

**3. Requirements Definition**

Defined reporting requirements based on stakeholder needs to monitor assessment progress efficiently. Key requirements include:

- Provide an overview of overall participation and completion status
- Enable progress tracking across organizational categories (e.g., Perangkat Daerah, Kelurahan, Fasilitas Kesehatan)
- Monitor progression across assessment stages to identify drop-off patterns in participant completion
- Allow flexible filtering to explore progress at different levels of detail

**4. Dashboard Planning**

Designed the dashboard structure and layout in rough sketch to ensure clear information hierarchy and usability.

<img width="2735" height="1823" alt="3" src="https://github.com/user-attachments/assets/51b129f1-b294-41ea-a27f-3707f65957da" />
<img width="2735" height="1823" alt="4" src="https://github.com/user-attachments/assets/44b0003e-e85c-4cd9-9a30-a9749093af07" />


**5. Data Modeling**

Prepared and structured the dataset to support stage-based analysis, ensuring consistency across different process steps. The model enables efficient aggregation, filtering, and comparison of assessment progress across organizations, categories, and stages.

**6. Metric Development**

Defined key metrics and created calculated measures using DAX, including:

- **Total Participants:** number of organizations involved in the assessment process
- **Stage Completion Count:** number of participants at each assessment stage
- **Completion Rate:** proportion of participants reaching final stages
- **Drop-off Rate:** decrease in participant count between consecutive stages
- **Category-Level Progress:** comparison of progress across organizational categories

**7. Visualization & Design**

The dashboard is designed with a hierarchical structure, starting from a high-level summary and progressing into detailed category-level analysis. This approach enables stakeholders to quickly understand overall progress while allowing deeper exploration when needed.

- Summary Overview
    
Provides a consolidated view of overall assessment progress, including completion rates and participant distribution across stages. Users can dynamically explore data by category through interactive filters and bookmarks, enabling flexible comparison.
    
    
- Category-Specific Analysis
    
Dedicated pages for each organizational category (*Perangkat Daerah*, *Kelurahan*, *Fasilitas Kesehatan*) present detailed progress tracking with a consistent layout. Each page includes completion rates by stage, organization-level filtering, submitted title records, and time-based progression analysis.
    
- Information Page

Provides supporting context for the dashboard, including the assessment timeline and key administrative information.

# Key Insights

1. Significant Drop-off After Initial Registration
Participation decreases considerably after the Account Update stage, indicating that many organizations encounter challenges when beginning the self-assessment process.
2. Lowest Completion in the Village Category
The largest decline occurs within the Kelurahan category, while other organizational groups maintain consistently higher completion rates throughout the assessment.
3. Submission Activity Peaks Near the Deadline
Most organizations submit their assessments close to the deadline, suggesting opportunities for earlier engagement and progress monitoring throughout the assessment period.

# Recommendations
Based on the analysis, several improvements could strengthen future assessment cycles:
- Provide clearer guidance and practical examples for assessment indicators.
- Offer targeted coaching and support for organizations with lower completion rates.
- Introduce milestone-based progress monitoring to identify participants requiring early intervention.
- Implement automated reminders based on assessment progress.

# Limitations

- Uses a static data extract rather than a live database connection.
- Dashboard was developed as a prototype near the end of the assessment cycle.
- Real-time refresh was not implemented due to database access constraints.

# Future Improvements

- Connect the dashboard directly to the live SQL database.
- Implement automated data refresh.
- Add alert mechanisms for stalled progress.
- Expand analytical features to support deeper performance evaluation.
