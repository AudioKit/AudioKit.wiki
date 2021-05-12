# ChowningReverb

This is was built using the JC reverb implentation found in FAUST.
According to the source code, the specifications for this implementation were
found on an old SAIL DART backup tape.

``` swift
public class ChowningReverb: Node 
```

This class is derived from the CLM JCRev function, which is based on the use of
networks of simple allpass and comb delay filters.  This class implements three series
allpass units, followed by four parallel comb filters, and two decorrelation delay lines in
parallel at the output.

## Inheritance

[`Node`](./Node)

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

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```
