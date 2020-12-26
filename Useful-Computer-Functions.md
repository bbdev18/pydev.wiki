# View PC Memory & CPU Usage:

## Overview
Environment: 
- OS: Windows 10, 
- Python Version: 3.6.0
- IDE: Sublime 3.2.2

This is a simple program that outputs the PC memory and CPU usage. We will be using two libraries that is `psutil` and `time`.
- `psutil`: _Cross-platform lib for process and system monitoring in Python._
- `time`: _Conversion of given time input into proper format._

Output:

```
PC Memory & CPU Usage

0: PC Memory: 89.3, CPU Usage: 59.7
1: PC Memory: 89.6, CPU Usage: 56.2
2: PC Memory: 89.7, CPU Usage: 54.7
3: PC Memory: 89.8, CPU Usage: 52.3
4: PC Memory: 89.8, CPU Usage: 60.8
5: PC Memory: 89.8, CPU Usage: 60.9
6: PC Memory: 89.9, CPU Usage: 64.9
7: PC Memory: 89.9, CPU Usage: 58.1
8: PC Memory: 89.9, CPU Usage: 53.1
9: PC Memory: 89.9, CPU Usage: 72.1
[Finished in 12.2s]

```

## Code

```python
import psutil
import time

print("PC Memory & CPU Usage\n")

for i in range(10):
	mem = psutil.virtual_memory()
	
	usage = psutil.cpu_percent(interval=1)
	print(str(i) + ": PC Memory: "+str(mem[2]) + ", CPU Usage: " +str(usage))

	time.sleep(0.1)
```

