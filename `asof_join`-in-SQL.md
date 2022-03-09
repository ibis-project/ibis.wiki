# Why?

`asof_join` is useful for joining a left table against a right time with a lower bound on a shared timestamp column between the two.

# How?

Adapted from https://stackoverflow.com/a/4070718

Thanks [@jayceslesar](https://github.com/jayceslesar) for working this out in [#3295](https://github.com/ibis-project/ibis/issues/3295).

```python
import ibis

# signal1 and signal2 are the left and right tables

following = (1, None)
win = ibis.range_window(following=following, order_by="timestamp_received")
class_ = signal2.mutate(
    timeend=signal2.timestamp_received.min().over(win)
)

res = signal1.left_join(
    class_,
    [
        signal1.timestamp_received >= class_.timestamp_received,
        (signal1.timestamp_received < class_.timeend) | class_.timeend.isnull(),
    ],
).select([signal1.value, signal1.field, signal1.timestamp_received, signal2.value])
```