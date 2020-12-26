# Introduction

> Referenced from w3schools

There are four collection data types in the Python programming language:
- List is a collection which is ordered and changeable. Allows duplicate members.
- Tuple is a collection which is ordered and unchangeable. Allows duplicate members.
- Set is a collection which is unordered and unindexed. No duplicate members.
- Dictionary is a collection which is unordered and changeable. No duplicate members.

Dictionaries are made up of key & value pairs denoted as `key:value` and a dictionary always has curly brackets `{}`.

```python
thisdict =	{
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964,
  "colors": ["red", "white", "blue"]
}
print(thisdict)
print(thisdict["brand"])
print(len(thisdict))
print(thisdict.get("model"))
print(thisdict.keys())
dict_values = thisdict.values()

thisdict_keys = thisdict.keys()

print(thisdict_keys) #before the change

thisdict["colors2"] = "pink"

print(thisdict) #after the change 

print(dict_values) #before the change

thisdict["year"] = 2020

print(dict_values) #after the change  
```

Output
```
{'brand': 'Ford', 'model': 'Mustang', 'year': 1964, 'colors': ['red', 'white', 'blue']}
Ford
4
Mustang
dict_keys(['brand', 'model', 'year', 'colors'])
dict_keys(['brand', 'model', 'year', 'colors'])
{'brand': 'Ford', 'model': 'Mustang', 'year': 1964, 'colors': ['red', 'white', 'blue'], 'colors2': 'pink'}
dict_values(['Ford', 'Mustang', 1964, ['red', 'white', 'blue'], 'pink'])
dict_values(['Ford', 'Mustang', 2020, ['red', 'white', 'blue'], 'pink'])
[Finished in 1.8s]
```