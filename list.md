# list

## Making a list
```python
l = ["egg", 42, True]
```

## Accessing item from list (indexing a list)
```python
print(l[0]) # outputs egg!!
print(l[-1]) # outputs last item, in this case, True
```

## Slicing a list
```python
#   0   1  2  3
a = [2, 3, 5, 4]
print(a[1:3])
print(a) # 3, 5 outputted
```

* In slicing notation `l[start:stop]` produces a new list that is a chunk of l beginning at index start, and stopping *before* index stop.
* we can leave off `start` which is by default `0`
* we can leave off `stop` which is by default `len(list)`
* `l[:]` is the easiest way to make a copy of `l`
* we can also have a third piece in the construct `l[start:stop:step]` where step is the amount the index changes in between each iteration
    - the most common use case is `l[::-1]` which reverses the list
