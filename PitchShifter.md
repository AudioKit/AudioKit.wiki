# PitchShifter

Faust-based pitch shfiter

``` swift
public class PitchShifter: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:shift:windowSize:crossfade:)`

Initialize this pitchshifter node

``` swift
public init(
        _ input: Node,
        shift: AUValue = shiftDef.defaultValue,
        windowSize: AUValue = windowSizeDef.defaultValue,
        crossfade: AUValue = crossfadeDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - shift: Pitch shift (in semitones)
  - windowSize: Window size (in samples)
  - crossfade: Crossfade (in samples)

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

### `shiftDef`

Specification details for shift

``` swift
public static let shiftDef 
```

### `shift`

Pitch shift (in semitones)

``` swift
@Parameter(shiftDef) public var shift: AUValue
```

### `windowSizeDef`

Specification details for windowSize

``` swift
public static let windowSizeDef 
```

### `windowSize`

Window size (in samples)

``` swift
@Parameter(windowSizeDef) public var windowSize: AUValue
```

### `crossfadeDef`

Specification details for crossfade

``` swift
public static let crossfadeDef 
```

### `crossfade`

Crossfade (in samples)

``` swift
@Parameter(crossfadeDef) public var crossfade: AUValue
```
