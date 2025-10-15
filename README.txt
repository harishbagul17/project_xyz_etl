
# Data Engineer ETL Assignment 🚀

## Goal
Showcase skills in analyzing business needs and delivering actionable insights using **Python & SQL**.

## Scenario
Company XYZ ran a promo for signature items **x, y, z**.  
They want to target customers aged **18-35** by analyzing **total quantities purchased**.

### Key Rules
- One receipt can have multiple items.  
- Quantities of unbought items are recorded as `NULL`.  
- Customers can have multiple sales; age is stored in the database.

## Objectives
1. Connect to the provided SQLite database.  
2. Calculate **total quantities per item per customer** (18-35 years old):  
   - Exclude items with zero purchases.  
   - Only integer quantities.  
3. Provide **two solutions**:  
   - Pure SQL  
   - Pandas  
4. Save results to **semicolon-delimited CSV files**.

## Sample Output
```
Customer;Age;Item;Quantity
1;21;x;10
2;23;x;1
2;23;y;1
2;23;z;1
3;35;z;2
```
*(Actual values depend on the database)*

## Folder Structure
```
project_xyz/
│
├─ database/                  
│     Data Engineer_ETL Assignment.db
├─ scripts/                  
│     main.py
├─ output/                    
│     customer_item_summary_sql.csv
│     customer_item_summary_pandas.csv
└─ README.md
```

## Run Instructions
1. Install Python 3.x and `pandas`.  
2. Open a terminal in `scripts/`.  
3. Execute the script:
```bash
python main.py
```
4. Check the `output/` folder for CSV results.

## Deliverables
- GitHub repository containing:  
  - SQLite database  
  - Python script (`main.py`)  
  - Output CSV files  
  - This README.md
