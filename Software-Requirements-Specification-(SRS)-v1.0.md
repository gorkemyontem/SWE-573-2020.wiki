# Table of Contents
- [Introduction](#Introduction)
  * [Purpose](#purpose)
  * [Intended Audience](#Intended)
  * [Intended Use](#IntendedUse)
  * [Scope](#scope)
  * [Definitions](#definitions)
  * [Overall Description](#overall)
  * [User Needs](#user)
  * [Assumptions and Dependencies](#assumptions)
  * [System Features and Requirements](#definitions)
    + [Functional Requirements](#)
    + [External Interface Requirements](#)
    + [System Features](#)
    + [Non-functional Requirements](#)

# Functional Requirements

## General 
* This project will be coded with Python > v3.5
* As a database PostgreSQL will be used. If we can get geographic data we will use the GIS extension. 

## Authentication System
* The system will be guarded by an authentication system
* Users will register with name, email and password. 
* Email confirmation email will be sent
* Users sign-in to the from a login page with email and password.
* Forget password flow will added

## Crawling
* Determine a subreddit such as /r/covid which related interventions. 
* Get 1000 data every day and store them into cloud
* Show crawl data in a dashboard


## Querying
* Users will be able to query with keywords
* Users will be able to filter by date range
* Users will be able to filter data by country, gender, and age
* The response will contain total numbers 
* A pagination system should be built

## Visualization 
* A dashboard will be built
* Appropriate charts will be used to display the data (pie, bar etc.)
* Datepicker, checkbox, radio button will be used to filter.

# Non-Functional Requirements
* Data should stored safely
* Appropriate db user must created
* DB connection should be SQL injection proof
* requests shouldn't take longer than ten seconds

# Scenarios
1. Scientist A registers to the application and verify its email
1. Scientist A signs in to the application and redirected to the dashboard
1. Dashboard displays recent data analysis
1. Scientist select filters and filter the data
1. All charts changes accordingly 

# Mockups
![](https://github.com/gorkemyontem/SWE-573-2020/blob/main/register.png)
![](https://github.com/gorkemyontem/SWE-573-2020/blob/main/login.png)
![](https://github.com/gorkemyontem/SWE-573-2020/blob/main/dashboard.png)