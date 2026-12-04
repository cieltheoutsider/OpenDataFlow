# OpenDataFlow — Project Vision

## 1. Project Overview

OpenDataFlow is a data engineering platform designed to automatically collect, clean, organize and deliver open data that is ready to use.

The main goal is to reduce the time and effort data analysts spend on repetitive data preparation tasks.

Instead of spending hours collecting and cleaning data, analysts can focus on analyzing information, solving more complex problems and helping people make better decisions.

## 2. Problem Statement

Open data is available from many different sources. However, it often comes in different formats, contains errors or has missing information, making it difficult to use directly.

Collecting, cleaning and organizing this data manually takes time and can lead to mistakes. It can also be difficult to repeat the same process and obtain consistent results.

OpenDataFlow aims to solve these problems by automating the entire process, from collecting raw data to delivering clean, reliable and ready-to-use datasets.

## 3. Project Vision

The long-term vision of OpenDataFlow is to build a reliable and flexible platform that can collect and process data from different sources.

The platform should be easy to maintain, adapt to new needs and grow as the amount of data increases.

Ultimately, OpenDataFlow aims to make open data easier to access, understand and use, allowing people to spend less time preparing data and more time creating value from it.

## 4. Target Users

### 4.1. Data Analyst

The data analyst is the main user of the data produced by OpenDataFlow.

Their goal is to access clean and reliable data without spending too much time collecting, cleaning and organizing it.

OpenDataFlow helps them focus on analyzing data and finding useful information.

### 4.2. Data Engineer

The data engineer is responsible for building, running and maintaining the data pipelines.

Their goal is to ensure that data is collected and processed correctly.

OpenDataFlow should allow them to easily manage existing pipelines, identify problems and add new data sources when needed.

## 5. Project Objectives

- **OBJECTIVE-01: Automate data collection:** Automatically collect data from open data sources.

- **OBJECTIVE-02: Preserve original data:** Keep a copy of the raw data before making any changes.

- **OBJECTIVE-03: Ensure data quality:** Detect errors, missing information and duplicate records.

- **OBJECTIVE-04: Deliver ready-to-use data:** Provide clean and organized datasets that can be used directly for analysis.

- **OBJECTIVE-05: Ensure reproducibility:** Make sure the same process produces consistent results when using the same input data.

- **OBJECTIVE-06:  Support future growth:** Make it easy to add new data sources and features without rebuilding the entire platform.

## 6. MVP Scope (v0.1)

The first version of OpenDataFlow will focus on collecting and processing historical weather data from La Rochelle, France, using the Open-Meteo API.

The main features of this version are:

- Automatically collect historical weather data.
- Save the original data without modifying it.
- Detect missing values, errors and duplicate records.
- Clean and organize the collected data.
- Store the processed data in a structured format.
- Calculate daily weather indicators.
- Allow users to run the entire process with a single command.
- Provide documentation and automated tests.

The goal is to build a simple but complete data pipeline that can serve as a foundation for future versions.

## 7. Out of Scope

The following features are not included in the first version:

- Real-time data processing.
- Integration of multiple data sources.
- Web interfaces and dashboards.
- Machine learning and artificial intelligence.
- Database integration.
- Automatic pipeline scheduling.
- Cloud deployment.

These features may be introduced in future versions as the project grows.

## 8. Success Criteria

The first version of OpenDataFlow will be considered successful when:

- The pipeline successfully collects weather data from Open-Meteo.
- The original data is saved without modification.
- The processed dataset contains the expected 168 hourly records.
- The processed data contains no duplicate records or missing required values.
- Daily weather indicators are correctly calculated for all seven days.
- Running the pipeline again with the same input produces consistent results without creating duplicate records.
- All automated tests pass.
- A new user can install and run the project by following the documentation.

## 9. Long-Term Vision

OpenDataFlow will grow step by step, starting with a simple weather data pipeline and gradually becoming a more complete data engineering platform.


 v0.1  Build a complete weather data pipeline. 
 v0.2  Introduce database storage and SQL-based transformations. 
 v0.3  Automate pipeline execution and monitoring. 
 v0.4  Integrate multiple open data sources. 
 v1.0  Deliver a reliable platform that is ready for deployment. 

Each version should build on the previous one while keeping the platform reliable, easy to maintain and well documented.

New technologies will be introduced when they solve a real problem, rather than simply increasing the complexity of the project.