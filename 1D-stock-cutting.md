# Problem Statement

We have a raw material - 10 meters steel bars. And there is a number of manufacturing orders. Each one consume one or more steel bar, requiring to cut different length from of the raw material. Length to cut can be starting from 0.5m up to 9.5m. So input is table, like:

MO1 6m
MO2 4m
MO3 9m
MO4 1m
Worst case - for each cut you take a new 10m bar. It is 4 bars for example.

Best case - use leftovers as much as possible. It is just 2 bars for example.

https://stackoverflow.com/q/79360800/16582

# Solution

To handle a one dimensional problem, set all the unused dimension to 1

Input File

```
i 10 1 1 100 bar
d 6 1 1 1 MO1
d 4 1 1 1 MO2
d 9 1 1 1 MO3
d 1 1 1 1 MO4
```

Output

```
packing MO3 into bar
packing MO4 into bar
packing MO1 into bar:2
packing MO2 into bar:2
all items in this level are packed
Cut bar:1 at 9
Cut bar:2 at 6
```

