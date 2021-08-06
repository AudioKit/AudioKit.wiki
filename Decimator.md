# Decimator

AudioKit version of Apple's Decimator Audio Unit

``` swift
public class Decimator: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:decimation:rounding:finalMix:)`

Initialize the decimator node

``` swift
public init(
        _ input: Node,
        decimation: AUValue = decimationDef.defaultValue,
        rounding: AUValue = roundingDef.defaultValue,
        finalMix: AUValue = finalMixDef.defaultValue) 
```

#### Parameters

  - input: Input node to process
  - decimation: Decimation (Percent) ranges from 0 to 100 (Default: 50)
  - rounding: Rounding (Percent) ranges from 0 to 100 (Default: 0)
  - finalMix: Final Mix (Percent) ranges from 0 to 100 (Default: 50)

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

### `decimationDef`

Specification details for decimation

``` swift
public static let decimationDef 
```

### `decimation`

Decimation (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(decimationDef) public var decimation: AUValue
```

### `roundingDef`

Specification details for rounding

``` swift
public static let roundingDef 
```

### `rounding`

Rounding (Percent) ranges from 0 to 100 (Default:​ 0)

``` swift
@Parameter(roundingDef) public var rounding: AUValue
```

### `finalMixDef`

Specification details for finalMix

``` swift
public static let finalMixDef 
```

### `finalMix`

Final Mix (Percent) ranges from 0 to 100 (Default:​ 50)

``` swift
@Parameter(finalMixDef) public var finalMix: AUValue
```

### `isStarted`

Tells whether the node is processing (ie. started, playing, or active)

``` swift
public var isStarted = true
```

## Methods

### `start()`

Function to start, play, or activate the node, all do the same thing

``` swift
public func start() 
```

### `stop()`

Function to stop or bypass the node, both are equivalent

``` swift
public func stop() 
```
