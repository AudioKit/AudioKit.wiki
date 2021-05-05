# AudioUnitContainer

Protocol for AudioKit nodes that have their own internal audio unit

``` swift
public protocol AudioUnitContainer 
```

## Default Implementations

### `instantiateAudioUnit(callback:)`

Register the audio unit subclass

``` swift
public func instantiateAudioUnit(callback: @escaping (AVAudioUnit) -> Void) 
```

#### Parameters

  - callback: Call back with all set up information

## Requirements

### AudioUnitType

Associated type of audio unit

``` swift
associatedtype AudioUnitType: AudioUnitBase
```

### ComponentDescription

Unique four-letter description

``` swift
static var ComponentDescription: AudioComponentDescription 
```

### internalAU

Internal audio unit

``` swift
var internalAU: AudioUnitType? 
```
