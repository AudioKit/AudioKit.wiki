# PhaseLockedVocoder

This is a phase locked vocoder. It has the ability to play back an audio
file loaded into an ftable like a sampler would. Unlike a typical sampler,
mincer allows time and pitch to be controlled separately.

``` swift
public class PhaseLockedVocoder: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(file:position:amplitude:pitchRatio:)`

Initialize this vocoder node

``` swift
public init(
        file: AVAudioFile,
        position: AUValue = positionDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue,
        pitchRatio: AUValue = pitchRatioDef.defaultValue
    ) 
```

#### Parameters

  - file: AVAudioFile to load into memory
  - position: Position in time. When non-changing it will do a spectral freeze of a the current point in time.
  - amplitude: Amplitude.
  - pitchRatio: Pitch ratio. A value of. 1  normal, 2 is double speed, 0.5 is halfspeed, etc.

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

### `positionDef`

Specification for position

``` swift
public static let positionDef 
```

### `position`

Position in time. When non-changing it will do a spectral freeze of a the current point in time.

``` swift
@Parameter(positionDef) public var position: AUValue
```

### `amplitudeDef`

Specification for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude.

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```

### `pitchRatioDef`

Specification for pitch ratio

``` swift
public static let pitchRatioDef 
```

### `pitchRatio`

Pitch ratio. A value of. 1  normal, 2 is double speed, 0.5 is halfspeed, etc.

``` swift
@Parameter(pitchRatioDef) public var pitchRatio: AUValue
```
