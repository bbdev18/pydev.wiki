# Introduction

Python makes reading in files quite easier, and just like with anything with Python there are many ways to do it...this is what I have used.

# Using tkinter

```python
import os
import tkinter
from tkinter import filedialog

file_dir = tkinter.filedialog.askopenfilename(title='Select text file')
with open(file_dir, 'r') as Text_file:
    for line in Text_file:
        print(line)
        fields = line.strip().split()
        print(fields)

Text_file.close()
head, tail = os.path.split(str(file_dir))
print("start of filename: " + head + " end of filename: " + tail)
```

# Using Pandas