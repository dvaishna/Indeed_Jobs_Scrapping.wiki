Welcome to the Indeed_Jobs_Scrapping wiki!

## Overview
This project aims to scrape IT job listings from Indeed, a popular job search platform, using web scraping techniques. The scraped data includes details such as job title, company name, location, work mode (remote/in-person/hybrid), Experience, and Salary. The goal is to gather relevant information about IT job opportunities available on Indeed and provide a structured dataset for further analysis. The process involves web scraping to gather data, data cleaning to ensure quality, and data visualization to derive meaningful insights. The pipeline is designed to provide users with a seamless experience in exploring and understanding the IT job market.


## Features
**Dynamic Search Parameters:** Users can specify the location and job title criteria in the input.csv file, allowing for a customizable and dynamic web scraping process.

**Web Scraping Indeed IT Jobs:** The project automates the interaction with Indeed.com, using the provided search criteria to retrieve relevant IT job listings.

**Data Cleaning Process:** Implementing a robust data cleaning process to ensure the quality and reliability of the scraped data. This step involves handling missing values, removing duplicates, and standardizing data formats.

**Data Visualization:** Creating visualizations to provide a clear representation of the IT job market trends. Visualizations may include graphs, charts, and other graphical elements to convey insights effectively.

## **Requirements**
* Python 3.x
* Selenium
* Pandas
* Tableau

## **Procedure**
* Clone the Repository
* Install Dependencies
* Open the input.csv file and specify the desired location and job title criteria. For example:
location, job_title
New York, Python Developer
San Francisco, Data Scientist
* Execute the scraping script
* Monitor Progress
* Once the scraping process is complete, the cleaned and structured data will be saved in the output.csv file. You can open this file to explore the scraped IT job listings.

### **Notes**
* Ensure that you have a stable internet connection during the scraping process.
* Customize the search criteria in the input.csv file according to your preferences.
* The scraping script may take some time, depending on the number of job listings and your internet speed.
* The existing code is configured to accommodate up to 5 simultaneous browsers. However, exercise caution to prevent system crashes. It is recommended to initiate the process with only 1 browser and progressively scale up from there.

