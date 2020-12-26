# Introduction

# Matplotlib

```python
import numpy as np
import matplotlib.pyplot as plt

x = [1,2,3,4,5]
y = [1,2,3,4,5]
t = x
y = [10,20,30,40,50]

plt.plot(x, y, '-',label="Actual Trends Weekday")
plt.plot(t, y_new, '.',label="Fit on actual data")
plt.xlabel('Time (Hours)')
plt.ylabel('Probability (%)')
plt.title('Actual Trend vs Fit')
plt.legend(loc="upper right")
plt.grid()
plt.show()

```

# Bokeh