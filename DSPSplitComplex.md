# Extensions on DSPSplitComplex

## Initializers

### `init(repeating:count:)`

Initialize a DSPSplitComplex with repeating values for real and imaginary splits

``` swift
init(repeating initialValue: Float, count: Int) 
```

#### Parameters

  - initialValue: value to set elements to
  - count: number of real and number of imaginary elements

### `init(repeatingReal:repeatingImag:count:)`

Initialize a DSPSplitComplex with repeating values for real and imaginary splits

``` swift
init(repeatingReal: Float, repeatingImag: Float, count: Int) 
```

#### Parameters

  - repeatingReal: value to set real elements to
  - repeatingImag: value to set imaginary elements to
  - count: number of real and number of imaginary elements

## Methods

### `deallocate()`

``` swift
func deallocate() 
```
