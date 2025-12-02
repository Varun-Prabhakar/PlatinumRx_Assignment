
# PlatinumRx Data Analyst Assignment  
Prepared by **Varun Prabhakar**

This repository contains my complete submission for the PlatinumRx Data Analyst Assignment, including SQL scripts, Python scripts, and the spreadsheet link as required.

---

##  Repository Structure

PlatinumRx_Assignment/
│
├── SQL/
│ ├── 01_Hotel_Schema_Setup.sql
│ ├── 02_Hotel_Queries.sql
│ ├── 03_Clinic_Schema_Setup.sql
│ └── 04_Clinic_Queries.sql
│
├── Python/
│ ├── 01_Time_Converter.py
│ └── 02_Remove_Duplicates.py
│
├── Spreadsheets/
│ └── Spreadsheet_Link.txt # Contains public Google Sheet link
│
└── README.md

yaml
Copy code

---

##  SQL Section  
The SQL folder includes:

- **Hotel Management System**
  - Schema setup  
  - Queries for:
    - Last booked room per user  
    - Billing amounts  
    - Bills above threshold  
    - Most & least ordered items (window functions)  
    - Second highest bills  

- **Clinic Management System**
  - Schema setup  
  - Queries for:
    - Revenue per sales channel  
    - Top customers  
    - Month-wise profit/loss  
    - Most profitable & second least profitable clinics  

All SQL scripts are structured and run-ready.

---

##  Spreadsheet Section  
A Google Sheet is used for:

- Fetching `ticket_created_at` using **XLOOKUP / INDEX-MATCH**
- Calculating:
  - **Same Day** ticket closure  
  - **Same Hour** ticket closure  
- Sheet link is provided inside `Spreadsheets/Spreadsheet_Link.txt`.

All formulas are visible in the sheet for verification.

---

##  Python Scripts  

### **01_Time_Converter.py**  
Converts minutes into human-readable format:  
`130 → 2 hrs 10 minutes`

### **02_Remove_Duplicates.py**  
Removes duplicate characters from a string using loops.

---

##  Screen Recording  
A short screen recording (hosted on Google Drive) demonstrates:

- Repository structure  
- Spreadsheet formulas  
- Google Doc answers  

(Drive link provided separately in the submission form.)

---

## ✔ Submission includes
- GitHub Repository  
- Google Spreadsheet (public viewer access)  
- Word Document (Google Doc with answers)  
- Screen Recording  

---

Thank you for reviewing my assignment.  
— **Varun Prabhakar**
