# Group, pivot and merge

df is a sales table. Every example runs on the course's practice data.

## Group

| Code | What it does |
| --- | --- |
| `df.groupby("store")["units"].sum()` | Total per store |
| `df.groupby(["store", "category"])["units"].mean()` | Two groups |
| `df.groupby("store").agg(orders=("order_id", "count"), units=("units", "sum"))` | Several named summaries |
| `df.groupby("store").mean(numeric_only=True)` | Average number columns only |
| `df.groupby("store")["units"].transform("sum")` | Group total on every row |

## Reshape

| Code | What it does |
| --- | --- |
| `df.pivot_table(index="store", columns="category", values="units", aggfunc="sum")` | Summary table, like Excel |
| `wide.melt(id_vars="City")` | Columns to rows |

## Combine

| Code | What it does |
| --- | --- |
| `df.merge(stores, on="store", how="left")` | Keep every row of df |
| `df.merge(stores, on="store", how="inner")` | Keep matches only |
| `df.merge(stores, on="store", how="outer", indicator=True)` | Show what did not match |
| `df.merge(stores, on="store", validate="many_to_one")` | Error if stores repeat |
| `pd.concat([df, more], ignore_index=True)` | Stack tables |

## Time

| Code | What it does |
| --- | --- |
| `df.set_index("order_date")["units"].resample("ME").sum()` | Monthly totals |
| `df["units"].pct_change()` | Change from the row before |
| `df["units"].rolling(7).mean()` | Average of the last 7 rows |
