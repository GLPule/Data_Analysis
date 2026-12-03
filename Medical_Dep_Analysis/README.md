# Medical Depot Inventory Analysis

A practice project that combines SQL, Excel, Python, and Power BI to assess medicine inventory, reorder risk, expiry risk, stock movements, and supplier delivery activity.

> This project uses fictional data for learning purposes. It must not be used for real medicine procurement, clinical, or treatment decisions.

## Project Workflow

1. Review the source CSV files in `Raw_Data/`.
2. Import the data into MySQL and define primary and foreign-key relationships.
3. Run the joins and data transformations in `MySQL_DataExtraction/Medical_Dep_Queries.sql`.
4. Validate the workbook in `Excel_DataValidation/Medical_Dep_Analysis.xlsx`.
5. Analyze the MySQL export in `Python_DataAnalysis/analysis.ipynb` and export Excel summaries.
6. Review results in `Power_BI_Visualisation/Medical_Inventory_Dashboard.pbix`.
7. Use `Business_Decisions/Business_Decision.docx` for the written findings and recommendations.

## Repository Structure

```text
Medical_Dep_Analysis/
|-- Raw_Data/
|   |-- medicines.csv
|   |-- suppliers.csv
|   |-- inventory.csv
|   |-- stock_movements.csv
|   |-- purchase_orders.csv
|   `-- README.txt
|-- MySQL_DataExtraction/
|   |-- Medical_Dep_Queries.sql
|   |-- Medical_Dep_EERD.mwb
|   |-- Medical_Dep_EERD.mwb.bak
|   |-- Medical_Dep_EERD.png
|   |-- medical_inventory.csv
|   |-- medical_inventory_distinct.csv
|   `-- stock_movement.csv
|-- Excel_DataValidation/
|   `-- Medical_Dep_Analysis.xlsx
|-- Python_DataAnalysis/
|   |-- analysis.ipynb
|   |-- reorder_analysis.xlsx
|   |-- expiry_analysis.xlsx
|   `-- target_analysis.xlsx
|-- Power_BI_Visualisation/
|   |-- Medical_Inventory_Dashboard.pbix
|   |-- Screenshots/Medical Dep Dashboard.png
|   `-- Icons/
`-- Business_Decisions/
    `-- Business_Decision.docx
```

## Data Model

The project contains five related datasets:

| Dataset | Records | Primary key | Purpose |
|---|---:|---|---|
| `medicines.csv` | 20 | `medicine_id` | Medicine names, categories, and dosage forms |
| `suppliers.csv` | 6 | `supplier_id` | Supplier names and cities |
| `inventory.csv` | 20 | `medicine_id` + `supplier_id` | Current quantities, reorder levels, expiry dates, and locations |
| `purchase_orders.csv` | 14 | `order_id` | Order dates, status, quantities, and ZAR costs |
| `stock_movements.csv` | 30 | `movement_id` | Receipts and issues over August to October 2026 |

The EERD connects stock movements, purchase orders, inventory, medicines, and suppliers through medicine and supplier relationships.

## Raw Data

- Medicines and stock belong to 20 medicine records.
- Inventory includes quantity and reorder thresholds.
- Purchase orders use South African rand (`ZAR`) for unit and total costs.
- Stock movements contain `RECEIPT` and `ISSUE` transaction types.
- Purchase-order movement history covers August to October 2026.
- Blank `delivery_date` values indicate delayed or pending orders.

## MySQL Analysis

`Medical_Dep_Queries.sql` includes:

- Primary-key and foreign-key constraints.
- Data-type corrections for inventory expiry dates and movement dates.
- Conversion of purchase-order delivery dates from text to `DATE`.
- Joined exports that combine inventory, medicines, suppliers, purchase orders, and stock movements.
- A distinct inventory/order export for reporting.
- A separate stock-movement export.

The generated exports are:

- `medical_inventory.csv`: joined inventory and stock-movement data.
- `medical_inventory_distinct.csv`: distinct medicine, inventory, order, and supplier data.
- `stock_movement.csv`: medicine and stock-movement detail.

#### ERRD

![MySql ERRD](MySQL_DataExtraction/Medical_Dep_EERD.png)

## Python Analysis

`analysis.ipynb` reads `MySQL_DataExtraction/medical_inventory.csv` with Pandas and produces three analyses:

### Reorder analysis

A medicine is marked `REORDER` when:

```text
Inventory Quatity <= reorder_level
```

The result is exported to `reorder_analysis.xlsx`.

### Expiry analysis

Expiry status is calculated from the current run date:

- `EXPIRED`: fewer than 0 days remaining.
- `URGENT`: 30 days or fewer remaining.
- `WARNING`: more than 30 and at most 60 days remaining.
- `SAFE`: more than 60 days remaining.

The result is exported to `expiry_analysis.xlsx`.

Because the notebook uses `datetime.today()`, expiry values and classifications change as the analysis date changes. The original raw-data practice note uses 5 November 2026 as a reference date, while the Power BI screenshot uses 12 November 2026.

### Target-stock analysis

The notebook sets a target stock level of 200 units and calculates:

```text
reorder_quantity = max(target_stock_units - Inventory Quantity, 0)
```

The result is exported to `target_analysis.xlsx`.

## Key Findings

The documented analysis identifies:

- 9 medicines below or at their reorder levels.
- 5 medicines within 30 days of expiry.
- 1 medicine within 30 to 60 days of expiry.
- Amoxicillin, Fluconazole, Furosemide, Insulin Regular, Lisinopril, Loratadine, Metformin, Omeprazole, and ORS Sachets as reorder priorities.
- Fluconazole, Loratadine, ORS Sachets, Metformin, and Insulin Regular as urgent expiry-review priorities.

Management recommendations include starting replenishment, prioritizing distribution and stock rotation, and monitoring medicines approaching expiry.

## Power BI Dashboard

The dashboard provides:

- Today date and inventory KPIs.
- Total inventory value and medicine count.
- Urgent-expiry and low-stock counts.
- Target stock gauge.
- Inventory quantity versus reorder level.
- Stock expiry distribution.
- Supplier delivery counts.
- Detailed medicine expiry table.
- Filters for category, order status, stock status, and medicine name.

Open `Power_BI_Visualisation/Medical_Inventory_Dashboard.pbix` in Microsoft Power BI Desktop to edit or refresh the report. A rendered view is available at `Power_BI_Visualisation/Screenshots/Medical Dep Dashboard.png`.

![PowerBI Dashboard](Power_BI_Visualisation/Screenshots/Medical%20Dep%20Dashboard.png)

## How to Run

### 1. MySQL

1. Create or select a MySQL database.
2. Import the five CSV files from `Raw_Data/`.
3. Correct data types and create keys with `MySQL_DataExtraction/Medical_Dep_Queries.sql`.
4. Run the join queries and export the result tables as CSV files.

### 2. Python

Required packages:

```bash
pip install pandas openpyxl
```

Open `Python_DataAnalysis/analysis.ipynb` and run the cells after confirming that `medical_inventory.csv` is in `MySQL_DataExtraction/`.

### 3. Excel and Power BI

- Open `Excel_DataValidation/Medical_Dep_Analysis.xlsx` for the validated workbook.
- Open `Python_DataAnalysis/*.xlsx` for notebook exports.
- Open `Power_BI_Visualisation/Medical_Inventory_Dashboard.pbix` in Power BI Desktop.

## Data Quality and Limitations

- The datasets are fictional and simplified for practice.
- Not every transaction is guaranteed to reconcile perfectly with the inventory snapshot.
- Blank delivery dates represent unresolved or pending orders.
- The Python expiry calculation depends on the machine's current date.
- `Inventory Quatity` is the notebook's existing misspelled column name, retained to match the SQL export.
- Numbers and findings should be interpreted as examples, not operational forecasts.
