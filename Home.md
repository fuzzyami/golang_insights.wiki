## Empty interface in golang

A type implements any interface comprising any subset of its methods and may therefore implement several distinct interfaces. For instance, all types implement the empty interface:

```
interface{}
```


## Using range to iterate slices
```
for index,element := range someSlice {
  // index is the index where we are
  // element is the element from someSlice for where we are
}
```

# Deleting an element in the slice w/o wasting memory:
```
//remove the i-th element from slice 'cl'
cl[i], cl[l-1], cl = cl[l-1], nil, cl[:l-1]
```

# validating values using govalidator
https://github.com/asaskevich/govalidator
```
 if !valid.IsNumeric(rID) {
```