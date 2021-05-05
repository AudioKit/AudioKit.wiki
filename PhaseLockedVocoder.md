# PhaseLockedVocoder

This is a phase locked vocoder. It has the ability to play back an audio
file loaded into an ftable like a sampler would. Unlike a typical sampler,
mincer allows time and pitch to be controlled separately.

``` swift
public class PhaseLockedVocoder: Node, AudioUnitContainer, Toggleable 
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

### `init(file:position:amplitude:pitchRatio:)`

Initialize this vocoder node

``` swift
public init(
        file: AVAudioFile,
        position: AUValue = 0,
        amplitude: AUValue = 1,
        pitchRatio: AUValue = 1
        ) 
```

#### Parameters

  - file: AVAudioFile to load into memory
  - position: Position in time. When non-changing it will do a spectral freeze of a the current point in time.
  - amplitude: Amplitude.
  - pitchRatio: Pitch ratio. A value of. 1  normal, 2 is double speed, 0.5 is halfspeed, etc.

## Properties

### `ComponentDescription`

Unique four-letter identifier "minc"

``` swift
public static let ComponentDescription 
```

### `internalAU`

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

### `positionDef`

Specification for position

``` swift
public static let positionDef 
```

### `position`

Position in time. When non-changing it will do a spectral freeze of a the current point in time.

``` swift
@Parameter public var position: AUValue
```

### `amplitudeDef`

Specification for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude.

``` swift
@Parameter public var amplitude: AUValue
```

### `pitchRatioDef`

Specification for pitch ratio

``` swift
public static let pitchRatioDef 
```

### `pitchRatio`

Pitch ratio. A value of. 1  normal, 2 is double speed, 0.5 is halfspeed, etc.

``` swift
@Parameter public var pitchRatio: AUValue
```

## Methods

### `start()`

Start the node

``` swift
@objc open func start() 
```

### `stop()`

Function to stop or bypass the node, both are equivalent

``` swift
@objc open func stop() 
```
