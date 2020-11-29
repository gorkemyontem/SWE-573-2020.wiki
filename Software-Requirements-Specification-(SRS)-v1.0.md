# Table of Contents
- [Introduction](#introduction)
- [Purpose](#purpose)
- [Intended Audience](#intended-audience)
- [Intended Use](#Intended-use)
- [Scope](#scope)
- [Definitions](#definitions)
- [Assumptions and Dependencies](#assumptions-and-dependencies)
- [System Features and Requirements](#system-features-and-requirements)
   * [General Features](#general-features)
   * [Functional Requirements](#functional-requirements)
     + [Authentication System](#authentication-system)
     + [Crawling](#crawling)
     + [Querying](#querying)
     + [Visualization](#visualization)
   * [Non-functional Requirements](#non-functional-requirements)
   * [Scenarios](#scenarios)
   * [Mockups](#mockups)
# Introduction
Sentiment Analyser is an open-source project for sentiment analysis. It extracts public information from various API and visualizes the data. It is made for scientists by developers. 

# Purpose
The purpose of Sentiment Analyser Software Requirements Specification (SRS) is to describe the software requirements for Sentiment Analyser. It is intended to serve as a basis for the development and a bridge between the developers and the stakeholders. 

The purpose of the current version of the SRS document is to clarify, validate, and verify the requirements for the next steps. The SRS captures and describes the desired behavior of the end product in a wide range of situations and its potential derivatives.

# Intended Audience
This project is a SaaS (Software as a service) application that is intended to use by scientists. 
 
# Intended Use
This project will collect information from Reddit about specified keywords for the English language on a specified date range, analyzes the data, and shows the trends, semantics, and data visualizations. It is intended to use data scientists mostly and give them a tool that they could do quick analysis depending on the keyword that they specified.

# Scope
This SaaS application will collect data from Reddit API and visualize the data. For the sake of the project only Covid Related posts will be considered as sources. The data will also be able to filtered by several filters for a better user experience. For initial purposes, this project focused on Reddit API only. No other API integration is intended at this time. This projects also follow the limitations of the API and it is limited by the request limits of Reddit API. SQLite will be used as a database technology. No cache mechanism or performance optimization system will be implemented in the initial version of this project. 

# Definitions
BR = Business Rules  
CO = Design and Implementation Constraints  
CR = Capacity Requirements  
IR = Interoperability Requirements  
OE = Operating Environment  
RR = Robustness Requirements  
ScaR = Scalability Requirements  
SR = Security Requirements  
SupR = Supportability Requirements  
UD = User Documentation  
UR = Usability Requirements  

# Assumptions and Dependencies
The project is not intended for the production environment. 
The duration of the project is limited by the end of SWE 573 course.

# System Features and Requirements
## General Features
* This project will be coded with Python > v3.5
* As a database PostgreSQL will be used. If we can get geographic data we will use the GIS extension. 

## Functional Requirements
### Authentication System
* The system will be guarded by an authentication system
* Users will register with name, email and password. 
* Email confirmation email will be sent
* Users sign-in to the from a login page with email and password.
* Forget password flow will added

### Crawling
* Determine a subreddit such as /r/covid which related interventions. 
* Get 1000 data every day and store them into cloud
* Show crawl data in a dashboard

### Querying
* Users will be able to query with keywords
* Users will be able to filter by date range
* Users will be able to filter data by country, gender, and age
* The response will contain total numbers 
* A pagination system should be built

### Visualization 
* A dashboard will be built
* Appropriate charts will be used to display the data (pie, bar etc.)
* Datepicker, checkbox, radio button will be used to filter.

## Non-Functional Requirements
* Data should stored safely
* Appropriate db user must created
* DB connection should be SQL injection proof
* requests shouldn't take longer than ten seconds

## Scenarios
1. Scientist A registers to the application and verify its email
1. Scientist A signs in to the application and redirected to the dashboard
1. Dashboard displays recent data analysis
1. Scientist select filters and filter the data
1. All charts changes accordingly 

## Mockups
![](https://github.com/gorkemyontem/SWE-573-2020/blob/main/register.png)
![](https://github.com/gorkemyontem/SWE-573-2020/blob/main/login.png)
![](https://github.com/gorkemyontem/SWE-573-2020/blob/main/dashboard.png)