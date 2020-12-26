# Introduction

Lists are really useful in python. Similar to arrays in C or Matlab, but much more user-friendly! Like with anything they do have their limitations. I sometimes tend to use lists more than I should than other data types like dictionaries.

# Basics

A list is denoted with two square brackets `[]` and a comma `,` between the values. The values can be any numbers and/or strings and more... For example:

Input:
```
my_list = [1, 2, 3,'a','b','c']
print(my_list)
```

Output:
```
[1, 2, 3,'a','b','c']
```


# Indexing, Slicing, & Selecting

You can access and value in the list by its index, for example `my_list[0]` (left to right) is the first index and thus the first value and `my_list[-1]` (right to left) is the last index and thus the last value. You can choose any other index in the list as well, for example `my_list[2]` or `my_list[-3]`.

You can also choose a range or slicing using:
- `my_list[:]` = [1, 2, 3,'a','b','c']
- `my_list[0:6]` = [1, 2, 3,'a','b','c']
  -  Note 0:6 adds up to 7 index positions, but when searching through the end index you used `6` is not used but included the previous one
- `my_list[0:2]` = [1, 2, 3]
- `my_list[3:6]` = [1, 2, 3]

# Attributes and appending

You can also get certain attributes use `len` of lists by getting its length for example:
- `print(len(my_list))`

And adding values to a list using `append` for example:
- `my_list.append(42)` = [1, 2, 3,'a','b','c',42]
  

# List comprehension

This is a super useful feature of lists and very pythonic:

```python
x = [i*2 for i in range(10)]
print(x)
```

```python
[0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

