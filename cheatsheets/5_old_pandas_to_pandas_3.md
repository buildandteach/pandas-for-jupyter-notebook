# Old pandas to pandas 3

Code from older tutorials that now fails or does nothing.

| Old code | In pandas 3 | Use now |
| --- | --- | --- |
| `df.applymap(f)` | Error | `df.map(f)` |
| `df.append(other)` | Error | `pd.concat([df, other])` |
| `df["x"][0] = 1` | No change | `df.loc[0, "x"] = 1` |
| `df["x"].fillna(0, inplace=True)` | No change | `df["x"] = df["x"].fillna(0)` |
| `df.fillna(method="ffill")` | Error | `df.ffill()` |
| `df.iteritems()` | Error | `df.items()` |
| `s[0]  # s has text labels` | Error | `s.iloc[0]` |
| `df.groupby("n").mean()  # with text columns` | Error | `df.groupby("n").mean(numeric_only=True)` |
| `s.resample("M")` | Error | `s.resample("ME")` |
| `df.pivot("a", "b", "c")` | Error | `df.pivot(index="a", columns="b", values="c")` |
| `pd.read_json(text)` | Error | `pd.read_json(StringIO(text))` |
| `df["name"].dtype == object` | False | `pd.api.types.is_string_dtype(df["name"])` |
