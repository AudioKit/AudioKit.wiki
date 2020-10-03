# OperationParameter

OperationParameters are simply arguments that can be passed into ComputedParameters
These could be numbers (floats, doubles, ints) or other operations themselves
Since parameters can be audio in mono or stereo format, the protocol
requires that an OperationParameter defines method to switch between stereo and mono

``` swift
public protocol OperationParameter: CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`

## Requirements

### toMono()

Require a function to produce a mono operation regarless of the mono/stereo nature of the parameter

``` swift
func toMono() -> Operation
```

### toStereo()

Require a function to produce a stereo operation regardless of the mono/stereo nature of the parameter

``` swift
func toStereo() -> StereoOperation
```
