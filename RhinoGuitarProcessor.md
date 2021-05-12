# RhinoGuitarProcessor

Guitar head and cab simulator.

``` swift
public class RhinoGuitarProcessor: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:preGain:postGain:lowGain:midGain:highGain:distortion:)`

Initialize this Rhino head and cab simulator node

``` swift
public init(
        _ input: Node,
        preGain: AUValue = preGainDef.defaultValue,
        postGain: AUValue = postGainDef.defaultValue,
        lowGain: AUValue = lowGainDef.defaultValue,
        midGain: AUValue = midGainDef.defaultValue,
        highGain: AUValue = highGainDef.defaultValue,
        distortion: AUValue = distortionDef.defaultValue
    ) 
```

#### Parameters

  - input: Input node to process
  - preGain: Determines the amount of gain applied to the signal before processing.
  - postGain: Gain applied after processing.
  - lowGain: Amount of Low frequencies.
  - midGain: Amount of Middle frequencies.
  - highGain: Amount of High frequencies.
  - distortion: Distortion Amount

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

### `preGainDef`

Specification details for pre gain

``` swift
public static let preGainDef 
```

### `preGain`

Gain applied before processing.

``` swift
@Parameter(preGainDef) public var preGain: AUValue
```

### `postGainDef`

Specification details for post gain

``` swift
public static let postGainDef 
```

### `postGain`

Gain applied after processing.

``` swift
@Parameter(postGainDef) public var postGain: AUValue
```

### `lowGainDef`

Specification details for low gain

``` swift
public static let lowGainDef 
```

### `lowGain`

Amount of Low frequencies.

``` swift
@Parameter(lowGainDef) public var lowGain: AUValue
```

### `midGainDef`

Specification details for mid gain

``` swift
public static let midGainDef 
```

### `midGain`

Amount of Middle frequencies.

``` swift
@Parameter(midGainDef) public var midGain: AUValue
```

### `highGainDef`

Specification details for high gain

``` swift
public static let highGainDef 
```

### `highGain`

Amount of High frequencies.

``` swift
@Parameter(highGainDef) public var highGain: AUValue
```

### `distortionDef`

Specification details for distortion

``` swift
public static let distortionDef 
```

### `distortion`

Distortion Amount

``` swift
@Parameter(distortionDef) public var distortion: AUValue
```
