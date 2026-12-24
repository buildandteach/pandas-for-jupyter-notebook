# Select, filter and update

df is a sales table. Every example runs on the course's practice data.

## Select

| Code | What it does |
| --- | --- |
| `df["units"]` | One column (Series) |
| `df[["store", "units"]]` | Several columns (DataFrame) |
| `df.loc[0:2, ["store", "units"]]` | By label, end included |
| `df.iloc[0:2, 0:3]` | By position, end left out |

## Filter

| Code | What it does |
| --- | --- |
| `df[df["units"] > 5]` | One condition |
| `df[(df["units"] > 5) & (df["store"] == "Dallas")]` | Both true |
| `df[(df["units"] > 5) \| (df["store"] == "Dallas")]` | Either true |
| `df[~df["store"].isin(["Austin", "Dallas"])]` | Not in a list |
| `df[df["units"].between(2, 4)]` | In a range, ends included |
| `df[df["product"].str.contains("key", case=False)]` | Text contains |
| `df.query("units > 5 and store == 'Dallas'")` | Condition as text |
| `df.nlargest(3, "units")` | Top 3 rows |

## Update

| Code | What it does |
| --- | --- |
| `df.loc[0, "units"] = 4` | One cell |
| `df.loc[df["store"] == "Austin", "units"] = 1` | Rows that match |
| `df["total"] = df["units"] * df["unit_price"]` | Add a column |
| `df = df.rename(columns={"units": "qty"})` | Rename a column |
| `df = df.drop(columns="category")` | Delete a column |
| `df = pd.concat([df, more], ignore_index=True)` | Add rows |
| `df = df.sort_values("order_id", ascending=False)` | Sort |
| `df = df.reset_index(drop=True)` | Renumber rows |
