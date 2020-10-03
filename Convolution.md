# Convolution

This module will perform partitioned convolution on an input signal using an
ftable as an impulse response.

``` swift
public class Convolution: Node, AudioUnitContainer, Tappable, Toggleable
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Tappable`](./Tappable), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:impulseResponseFileURL:partitionLength:)`

Initialize this convolution node

``` swift
public init(_ input: Node, impulseResponseFileURL: URL, partitionLength: Int = 2_048)
```

#### Parameters

  - partitionLength: Partition length (in samples). Must be a power of 2. Lower values will add less latency, at the cost of requiring more CPU power.

## Properties

### `ComponentDescription`

Unique four-letter identifier "conv"

``` swift
let ComponentDescription
```

### `internalAU`

Internal audio unit

``` swift
var internalAU: AudioUnitType?
```
