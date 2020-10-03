# AudioUnitContainer

Protocol for AudioKit nodes that have their own internal audio unit

``` swift
public protocol AudioUnitContainer
```

## Requirements

### ComponentDescription

Unique four-letter description

``` swift
var ComponentDescription: AudioComponentDescription
```

### internalAU

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```
