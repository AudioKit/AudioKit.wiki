# Extensions on RangeReplaceableCollection

## Initializers

### `init(zeros:)`

Initialize array with zeros, ~10x faster than append for array of size 4096

``` swift
public init(zeros count: Int) 
```

#### Parameters

  - count: Number of elements in the array
