This example and the methodology is drawn from this great write-up on
different ways to `ffill` in SQL:

https://www.andrewvillazon.com/forward-fill-values-t-sql/#3-combining-window-functions-and-subqueries

``` python
import ibis
import pandas as pd
import numpy as np
from datetime import date
```

Let's set up a dummy table to test our `ffill` implementation on:

``` python
df = pd.DataFrame(
    {
        "event_id": [1] * 4 + [2] * 6 + [3] * 2,
        "measured_on": map(
            date, [2021] * 12, [6] * 4 + [5] * 6 + [7] * 2, range(1, 13)
        ),
        "measurement": np.nan,
    }
)

df.at[1, "measurement"] = 5.
df.at[4, "measurement"] = 42.
df.at[5, "measurement"] = 42.
df.at[7, "measurement"] = 11.
df
```

``` example
    event_id measured_on  measurement
0          1  2021-06-01          NaN
1          1  2021-06-02          5.0
2          1  2021-06-03          NaN
3          1  2021-06-04          NaN
4          2  2021-05-05         42.0
5          2  2021-05-06         42.0
6          2  2021-05-07          NaN
7          2  2021-05-08         11.0
8          2  2021-05-09          NaN
9          2  2021-05-10          NaN
10         3  2021-07-11          NaN
11         3  2021-07-12          NaN
```

Now load that up in Ibis:

``` python
con = ibis.pandas.connect({"t": df})
t = con.table("t")
t.head().execute()
```

``` example
   event_id measured_on  measurement
0         1  2021-06-01          NaN
1         1  2021-06-02          5.0
2         1  2021-06-03          NaN
3         1  2021-06-04          NaN
4         2  2021-05-05         42.0
```

What's our goal here? To forward fill the `measurement` column to fill
in the `NaN` / `NULL` values within the same `event_id`.

The first step is to create a new column, `grouper`, with a window
grouped by `event_id` and ordered by `measured_on`. We'll then `count`
`measurement` over that window:

``` python
win = ibis.window(group_by=t.event_id, order_by=t.measured_on, following=0)
grouped = t.mutate(grouper=t.measurement.count().over(win))
grouped.execute()
```

``` example
    event_id measured_on  measurement  grouper
0          1  2021-06-01          NaN        0
1          1  2021-06-02          5.0        1
2          1  2021-06-03          NaN        1
3          1  2021-06-04          NaN        1
4          2  2021-05-05         42.0        1
5          2  2021-05-06         42.0        2
6          2  2021-05-07          NaN        2
7          2  2021-05-08         11.0        3
8          2  2021-05-09          NaN        3
9          2  2021-05-10          NaN        3
10         3  2021-07-11          NaN        0
11         3  2021-07-12          NaN        0
```

We have a column `grouper` that provides a running count of the non-null
values within a given partition of `event_id`. Now we can use another
window to take the maximum value of `measurement` as the fill value,
grouped by `event_id` and our new `grouper` column.

``` python
result = (
    grouped.group_by([grouped.event_id, grouped.grouper])
    .mutate(ffill=grouped.measurement.max())
    .execute()
)
result
```

``` example
    event_id measured_on  measurement  grouper  ffill
0          1  2021-06-01          NaN        0    NaN
1          1  2021-06-02          5.0        1    5.0
2          1  2021-06-03          NaN        1    5.0
3          1  2021-06-04          NaN        1    5.0
4          2  2021-05-05         42.0        1   42.0
5          2  2021-05-06         42.0        2   42.0
6          2  2021-05-07          NaN        2   42.0
7          2  2021-05-08         11.0        3   11.0
8          2  2021-05-09          NaN        3   11.0
9          2  2021-05-10          NaN        3   11.0
10         3  2021-07-11          NaN        0    NaN
11         3  2021-07-12          NaN        0    NaN
```

It worked! The first row remains `NaN` because there is no value to
forward fill. The last two rows are also still `NaN` because they are in
a separate `event_id` that has no known `measurement` values.

We can also use the same trick for a backwards fill with only one small
change: If we change the `order_by` in the window function to sort
`measured_on` in descending order.

``` python
win = ibis.window(group_by=t.event_id, order_by=ibis.desc(t.measured_on), following=0)
grouped = t.mutate(grouper=t.measurement.count().over(win))

result = (
    grouped.group_by([grouped.event_id, grouped.grouper])
    .mutate(bfill=grouped.measurement.max())
    .execute()
)
result
```

``` example
    event_id measured_on  measurement  grouper  bfill
0          1  2021-06-01          NaN        1    5.0
1          1  2021-06-02          5.0        1    5.0
2          1  2021-06-03          NaN        1    5.0
3          1  2021-06-04          NaN        0    NaN
4          2  2021-05-05         42.0        3   42.0
5          2  2021-05-06         42.0        3   42.0
6          2  2021-05-07          NaN        3   42.0
7          2  2021-05-08         11.0        2   11.0
8          2  2021-05-09          NaN        2   11.0
9          2  2021-05-10          NaN        1    NaN
10         3  2021-07-11          NaN        0    NaN
11         3  2021-07-12          NaN        0    NaN
```
