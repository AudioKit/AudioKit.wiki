# Extensions on Array

## Methods

### `downSample(to:)`

Takes an array of floating point values and down samples it to have a lesser number of samples
Returns an array of downsampled floating point values

``` swift
func downSample(to sampleCount: Int = 128) -> [Element] 
```

Parameters:

  - sampleCount: the number of samples we will downsample the array to
