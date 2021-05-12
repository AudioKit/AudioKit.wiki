# AutoWah

An automatic wah effect, ported from Guitarix via Faust.

``` swift
public class AutoWah: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:wah:mix:amplitude:)`

Initialize this autoWah node

``` swift
public init(
        _ input: Node,
        wah: AUValue = wahDef.defaultValue,
        mix: AUValue = mixDef.defaultValue,
        amplitude: AUValue = amplitudeDef.defaultValue
        ) 
```

#### Parameters

  - input: Input node to process
  - wah: Wah Amount
  - mix: Dry/Wet Mix
  - amplitude: Overall level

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

### `wahDef`

Specification details for wah

``` swift
public static let wahDef 
```

### `wah`

Wah Amount

``` swift
@Parameter(wahDef) public var wah: AUValue
```

### `mixDef`

Specification details for mix

``` swift
public static let mixDef 
```

### `mix`

Dry/Wet Mix

``` swift
@Parameter(mixDef) public var mix: AUValue
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Overall level

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```
