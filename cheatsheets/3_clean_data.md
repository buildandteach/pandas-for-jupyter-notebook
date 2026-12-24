# Clean data

df is a sales table. Every example runs on the course's practice data.

## Missing data

| Code | What it does |
| --- | --- |
| `df.isna().sum()` | Count missing per column |
| `df[df.isna().any(axis=1)]` | Show rows with gaps |
| `df["units"] = df["units"].fillna(0)` | Fill with a value |
| `df = df.dropna(subset=["unit_price"])` | Drop rows missing a price |
| `df["unit_price"].ffill()` | Copy the value above |

## Duplicates

| Code | What it does |
| --- | --- |
| `df.duplicated().sum()` | Count repeated rows |
| `df = df.drop_duplicates()` | Remove repeated rows |
| `df.drop_duplicates(subset="store")` | Keep the first of each store |

## Text

| Code | What it does |
| --- | --- |
| `df["store"].str.strip()` | Remove outer spaces |
| `df["store"].str.title()` | Capitalize Each Word |
| `df["store"].str.replace(" ", "_")` | Replace text |
| `money.str.replace(r"[$,]", "", regex=True).astype(float)` | "$1,200" to 1200.0 |

## Types and dates

| Code | What it does |
| --- | --- |
| `df["units"].astype("Int64")` | Whole numbers, gaps allowed |
| `pd.to_numeric(raw, errors="coerce")` | Bad numbers become missing |
| `pd.to_datetime(raw, errors="coerce")` | Bad dates become missing |
| `df["order_date"].dt.month` | Month number |
| `df["order_date"].dt.day_name()` | Day of the week |
