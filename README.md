##Regex Data Extraction System

This project is a simple Command Line Interface (CLI) application built in Python that extracts valid data entries from a text file (data.txt) using regular expressions (regex).
It helps validate and filter data such as emails, phone numbers, URLs, hashtags, credit card numbers, and more.

##Features
Extracts and validates:


 Email addresses


 URLs


 Phone numbers


 Credit card numbers


 Time (12-hour & 24-hour formats)


 HTML tags


 Hashtags


 Currency values (USD format)


Interactive CLI menu


Reads data directly from a file (data.txt)


Displays only valid entries based on regex patterns



##Project Structure

├── regex_extractor.py  # Main Python script
├── data.txt         # File containing raw data
└── README.md        # Documentation



##How It Works
Regex Patterns


The script defines regex patterns for different categories such as emails, phone numbers, URLs, etc.


Load Data


The program loads data from data.txt.


Each line is treated as a separate entry.


Extract Category


The user selects a category (e.g., Email).


The script checks each entry against the regex pattern.


Only valid matches are displayed.


Interactive CLI Menu


Displays a numbered menu of categories.


User selects a category.


Results are displayed or a message shows if no valid entries were found.


Exit


The user can exit by selecting the last menu option.



##How To Use
-Place your raw data inside data.txt. Example:

 user@example.com
123-456-7890
https://example.com
invalid-email@com
<html>
#hashtag
$1,200.50

-Run the script:

 python3 regex_extractor.py

-Example menu:

 REGEX DATA EXTRACTION SYSTEM
Choose category to extract valid data:
1. Email
2. URL
3. Phone
4. Credit Card
5. Time
6. HTML Tag
7. Hashtag
8. Currency
9. Exit

-Select a category (e.g., 1 for Email).
-The program will display only valid entries.



##Requirements
Python 3.x


data.txt file containing input data which is already there but feel free to add on your data in the file



##Example Output
If data.txt contains:
user@example.com
invalid-email@
https://openai.com
123-456-7890

And you select Email, the program will show:
Valid Email entries found in file:
 user@example.com
