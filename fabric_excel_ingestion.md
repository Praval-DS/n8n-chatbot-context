# Microsoft Fabric -- Ingest Excel (Multi-Sheet) with Spark to Delta (Lakehouse)

## Overview

**Goal:** Read an Excel workbook with multiple sheets (Global Superstore 2016.xlsx) using pandas, then write one Delta table per sheet (bronze schema) in a Fabric Lakehouse, so the data is queryable via the SQL Endpoint and Power BI.

***

## Step-by-Step

### A) Open Fabric & Lakehouse

1. Sign in to Fabric ([app.fabric.microsoft.com](https://app.fabric.microsoft.com)).
2. Open your Workspace and select the Lakehouse where you will ingest data.

![Fabric Home / Workspace](.gitbook/assets/excel_ingestion_p1_img1.jpeg)

3. Navigate from CDO -> Notebook -> bronze.
4. As we follow medallion architecture, all the ingestion of source data happens at the bronze layer.
5. When starting a new project, create a folder with a similar name to organize notebooks.

![CDO workspace showing Notebook folder](.gitbook/assets/excel_ingestion_p2_img2.jpeg)

![Notebook folder contents showing Bronze folder](.gitbook/assets/excel_ingestion_p2_img3.jpeg)

6. Click on **+New Item** button and search for "notebook" in the search bar, select any notebook option you see (they are all the same).

![New Item dialog with notebook options](.gitbook/assets/excel_ingestion_p3_img5.jpeg)

7. A notebook by default needs to be attached to a data source (Lakehouse/Warehouse/EventHouse). Click on **Add data items** -> Choose your existing lakehouse (in our case LH\_CDO).

![Notebook with Add data items button](.gitbook/assets/excel_ingestion_p3_img6.jpeg)

![Notebook showing existing data sources option](.gitbook/assets/excel_ingestion_p3_img7.jpeg)

![OneLake catalog showing LH\_CDO selected](.gitbook/assets/excel_ingestion_p4_img8.png)

***

### B) Upload the Excel Workbook to Files

1. In the Lakehouse **Files** pane, create a folder with an appropriate name, click **Upload** and select `Global_Superstore_2016.xlsx`.

![Files pane showing upload options](.gitbook/assets/excel_ingestion_p5_img9.png)

![New subfolder dialog](.gitbook/assets/excel_ingestion_p5_img10.png)

![Upload menu with file upload option](.gitbook/assets/excel_ingestion_p5_img11.png)

2. Make sure to click on **Refresh** once the upload is finished, then click on Files again and navigate to your created folder to confirm the file is present.
3. Hover over the file you uploaded and click on three dots. This shows an overlay with the option **"Copy ABFS path"** -- click on this.

![File context menu showing Copy ABFS path](.gitbook/assets/excel_ingestion_p6_img12.png)

You just copied the absolute path to your file. This will be used in your code to ingest the data.

***

### Some Quick Introductions to Notebooks

**What is a Fabric notebook?** A browser-based, cell-by-cell workspace where you run code + SQL + markdown against data in your Lakehouse/Warehouse/KQL DB, using the Fabric Spark runtime.

**Key concepts:**

* **Cells**: Each cell has a type (**Python/PySpark**, **SQL**, **Markdown**). Run individually or run all. (Use Shift + Enter)
* **Runtime (compute)**: Fabric auto-manages Spark. Sessions start on first run; jobs scale as needed.
* **Environments**: Optional per-notebook package sets (e.g., openpyxl, pandas) to keep dependencies consistent.
* **Outputs & Tables**: Writes to **Delta** become queryable in the **Tables** pane and via the **SQL Endpoint**.

Shortcuts come in handy when dealing with notebooks. To learn more, explore [53 Shortcuts for Jupyter Notebook](https://towardsdatascience.com/jypyter-notebook-shortcuts-bf0101a98330).

**Common operations:**

**Read a file from Files** (Lakehouse attached):

```python
import pandas as pd
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate()

XLSX = "/lakehouse/default/Files/landing/excel/Global_Superstore_2016.xlsx"  # local mount

# Single sheet
pdf = pd.read_excel(XLSX, sheet_name="Orders")  # or 0 for first sheet
df  = spark.createDataFrame(pdf)

# Multi-sheet
all_sheets = pd.read_excel(XLSX, sheet_name=None)  # dict: {sheet_name: pandas_df}
dfs = {name: spark.createDataFrame(pdf) for name, pdf in all_sheets.items()}
```

**Write a Delta table** (appears in Tables pane):

```python
df.write.mode("overwrite").format("delta").saveAsTable("bronze.sample")
```

**Query with SQL:**

```sql
%%SQL
SELECT COUNT(*) AS rows FROM bronze.sample;
```

***

### C) Paste and Run the Minimal Ingestion Code (Single Cell)

If you would like to understand the code, open notebook **"NB\_INGEST\_EXCEL"**. Otherwise, paste the code below into a single cell and run it. Edit only the variables under CONFIG.

![Notebook folder showing NB\_INGEST\_EXCEL](.gitbook/assets/excel_ingestion_p7_img13.jpeg)

```python
import pandas as pd, re
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate()

# ── CONFIG ──────────────────────────────────────────────
XLSX_PATH  = "abfss://ffb370c1-c77b-4e94-a18e-32682e8da19b@onelake.dfs.fabric.microsoft.com/6d4ca419-89d0-4e59-996f-8d6c1ad0e56e/Files/adhoc/global_superstore_2016.xlsx"
TARGET_DB  = "bronze"
BASE_NAME  = "superstore"
MODE       = "overwrite"
SHEET_LIST = None
# ────────────────────────────────────────────────────────

_name_rx = re.compile(r"[^a-zA-Z0-9_]+")

def _to_local_lakehouse_path(path: str) -> str:
    if path.startswith("/lakehouse/default"):
        return path
    marker = "/Files/"
    i = path.find(marker)
    return "/lakehouse/default" + path[i:] if i != -1 else path

def sanitize(s: str) -> str:
    return _name_rx.sub("_", (s or "sheet1")).strip("_").lower()

def normalize_columns(pdf: pd.DataFrame) -> pd.DataFrame:
    pdf = pdf.copy()
    pdf.columns = [
        _name_rx.sub("_", str(c).strip().lower().replace(" ", "_"))
        for c in pdf.columns
    ]
    return pdf

local_path = _to_local_lakehouse_path(XLSX_PATH)
xls = pd.ExcelFile(local_path)
sheets = SHEET_LIST or xls.sheet_names
if not sheets:
    raise ValueError("No sheets found.")

created = {}
for sh in sheets:
    pdf = pd.read_excel(xls, sheet_name=sh)
    pdf = normalize_columns(pdf)
    sdf = spark.createDataFrame(pdf)
    tbl = f"{TARGET_DB}.{BASE_NAME}_{sanitize(sh)}"
    sdf.write.format("delta").mode(MODE).saveAsTable(tbl)
    cnt = spark.table(tbl).count()
    print(f"{tbl}: {cnt} rows")
    created[tbl] = cnt

print("Ingestion complete:", created)
```

***

### D) Verify Created Tables and Run Quick SQL

1. In the Lakehouse **Tables** pane, confirm three tables exist under the bronze schema.

![Spark job output showing created tables](.gitbook/assets/excel_ingestion_p9_img14.png)

![Explorer showing superstore tables under bronze](.gitbook/assets/excel_ingestion_p9_img15.png)

2. Run quick checks in a SQL cell:

```sql
%%SQL
SELECT COUNT(*) AS rows FROM bronze.superstore_orders;
SELECT COUNT(*) AS rows FROM bronze.superstore_people;
SELECT COUNT(*) AS rows FROM bronze.superstore_returns;
```

![SQL query output showing row counts](.gitbook/assets/excel_ingestion_p10_img16.png)

Expected results:

| Table                      | Row Count |
| -------------------------- | --------- |
| bronze.superstore\_orders  | 51,290    |
| bronze.superstore\_people  | 24        |
| bronze.superstore\_returns | 1,079     |
