# Layoffs Data Analysis Project 

**Key Goals?** 
I cleaned up a messy dataset of layoffs of companies to make it reliable for analysis.  I removed duplicates, fixed typos, and filled in missing values, preparing it for analysis, and identifying trends, in layoffs  by company, industry and country.

### **Data cleaning steps:**  

1. **Removing Duplicates**
   Created staging tables (`layoffs_staging` and `layoffs_staging2`) to preserve raw data. (Made a backup of the raw data) 
   Spotted repeat entries (like two entries for "Casper") and deleted them.  

2. **Standardised messy details**  
   Fixed inconsistent categories  
   Merged *"cryptocurrency"* and *"crypto"* into one category: **"crypto"**.  
   Cleaned country names (e.g., *"United States."* became *"United States"*).  
   Trimmed spaces in company names (so "Google " became "Google").  

3. **Handled missing data**  
   Replaced blank *industry* fields with `NULL` to avoid confusion.  
   Filled in missing industries using existing data (e.g., used "Airbnb’s" industry for its missing entries).  
   Deleted 361 rows where both the number and the percentage of layoffs were missing  

4. **Fixed dates**  
   Turned text-based dates (like *"3/12/2022"*) into proper `DATE` format for smoother analysis.  

## **How to run this project**  

1. **download the files**  
   **Dataset**: layoffs.csv   
   **SQL scripts**: SQL-Scripts/Data_Cleaning.sql and Data_Exploration.sql (written for MySQL).  

2. **Run the SQL scripts** *(in this order)*  
   **First**: `Data_Cleaning.sql` - cleaning the raw data.  
   **Then**: `Data_Exploration.sql` - digs into trends (like "Which industries laid off the most?").  

## **What I discovered**   

**5 duplicate rows** were removed (e.g., "Casper" was listed twice).  
**"Crypto"** became the standard name for all crypto-related industries.  
**361 incomplete rows** were removed, which left 1,995 of the 2,361 rows  

## Key Insights 
**Biggest layoffs**: Amazon (18,150 employees across 2022 and early 2023).  
**Peak layoffs**: January 2023 (84,714 employees).  
**Period covered**: March 2020 to March 2023.
