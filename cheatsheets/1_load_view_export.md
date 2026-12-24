# Load, view and export

df is a sales table. Every example runs on the course's practice data.

## Load

| Code | What it does |
| --- | --- |
| `pd.read_csv("sales.csv")` | Load a CSV file |
| `pd.read_csv("sales.csv", parse_dates=["order_date"])` | Read a column as dates |
| `pd.read_csv("sales.csv", usecols=["store", "units"])` | Load only some columns |
| `pd.read_csv("sales.csv", nrows=100)` | Load only the first 100 rows |
| `pd.read_excel("customers_messy.xlsx", skiprows=3)` | Load Excel, skipping title rows |
| `pd.read_json("city_temps.json")` | Load a JSON file |

## Create

| Code | What it does |
| --- | --- |
| `pd.DataFrame({"a": [1, 2], "b": [3, 4]})` | From columns |
| `pd.DataFrame([{"a": 1}, {"a": 2}])` | From rows |
| `pd.Series([1, 2], index=["x", "y"])` | One labelled column |

## View

| Code | What it does |
| --- | --- |
| `df.head()` | First 5 rows |
| `df.sample(5)` | 5 random rows |
| `df.shape` | Rows and columns |
| `df.info()` | Types and missing values |
| `df.describe()` | Summary of number columns |
| `df["store"].value_counts()` | Count each value |
| `df["store"].nunique()` | How many different values |

## Export

| Code | What it does |
| --- | --- |
| `df.to_csv("out.csv", index=False)` | CSV without row numbers |
| `df.to_excel("out.xlsx", index=False)` | Excel (needs openpyxl) |
| `df.to_json("out.json", orient="records", date_format="iso")` | JSON, one object per row |
| `df.to_parquet("out.parquet")` | Small and fast (needs pyarrow) |
