# Sorting

## sort0
* until we've done it n-1 times
  * until we've passed through the array:
    * compare adjacent elements, swapping them if necessary
* we can actually stop the outer loop if we ever make a full pass with no swaps

## sort1
```
 for j = 0, ..., n:
 indexOfSmall = j
  for i=j+1,j+2,...n:
     if a[i] < a[indexOfSmall]:
         indexOfSmall = i
  swap(a, indexOfSmall, j)
```

## sort2
```
border = 1
while border <= n:
    insert(a, 1)
    border += 1

def insert(a, newIndex):
    newThing = a[newIndex]
    i = newIndex - 1
    while newThing < a[i]
        a[i+1] = a[i]
        i -= 1
    a[i+1] = newThing
```

## sort3
```
def sort3r(arr, low, high):
    if (high - low) <= 1:
        return
    mid = (high + low) // 2
    sort3r(arr, low, mid)
    sort3r(arr, mid, high)
    merge(arr, low, mid, high)
```





## sort4
* pick one, put the things smaller than the one to the left; the things bigger to the right.
* recursively sort the 2 subarrays