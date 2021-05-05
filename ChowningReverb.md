# ChowningReverb

This is was built using the JC reverb implentation found in FAUST.
According to the source code, the specifications for this implementation were
found on an old SAIL DART backup tape.

``` swift
public class ChowningReverb: Node, AudioUnitContainer, Toggleable 
```

This class is derived from the CLM JCRev function, which is based on the use of
networks of simple allpass and comb delay filters.  This class implements three series
allpass units, followed by four parallel comb filters, and two decorrelation delay lines in
parallel at the output.

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

## Initializers

### `init(_:)`

Initialize this reverb node

``` swift
public init(
        _ input: Node
        ) 
```

#### Parameters

  - input: Input node to process

## Properties

### `ComponentDescription`

Unique four-letter identifier "jcrv"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```
