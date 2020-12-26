# Introduction

## Dataframes

```python
import pandas as pd
data = [1,2,3,4,5]
data2 = [10,20,30,40,50]
data3 = [100,200,300,400,500]
df = pd.DataFrame(data, columns=['time_of_day'])
print(df)
# print(len(df.columns))
col_num = len(df.columns)
print(col_num)
df.insert(col_num, "Age", data2, True) 
print(df)

col_num = len(df.columns)
print(col_num)
df.insert(col_num, "Age", data3, True) 
print(df)
col_num = len(df.columns)
print(col_num)
```

Output
```
   time_of_day
0            1
1            2
2            3
3            4
4            5
1
   time_of_day  Age
0            1   10
1            2   20
2            3   30
3            4   40
4            5   50
2
   time_of_day  Age  Age
0            1   10  100
1            2   20  200
2            3   30  300
3            4   40  400
4            5   50  500
3
[Finished in 2.8s]
```