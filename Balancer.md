# Balancer

This node outputs a version of the audio source, amplitude-modified so
that its rms power is equal to that of the comparator audio source. Thus a
signal that has suffered loss of power (eg., in passing through a filter
bank) can be restored by matching it with, for instance, its own source. It
should be noted that this modifies amplitude only; output signal is not
altered in any other respect.

``` swift
public class Balancer: Node, AudioUnitContainer, Toggleable 
```

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:comparator:)`

Initialize this balance node

``` swift
public init(_ input: Node, comparator: Node) 
```

#### Parameters

  - input: Input node to process
  - comparator: Audio to match power with

## Properties

### `ComponentDescription`

Unique four-letter identifier "blnc"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```
