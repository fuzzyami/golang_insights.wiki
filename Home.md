## empty interface in golang

A type implements any interface comprising any subset of its methods and may therefore implement several distinct interfaces. For instance, all types implement the empty interface:

```
interface{}
```


##using range to iterate slices
```
for index,element := range someSlice {
  // index is the index where we are
  // element is the element from someSlice for where we are
}
```