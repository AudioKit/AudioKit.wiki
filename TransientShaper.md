# TransientShaper

Transient shaper

``` swift
public class TransientShaper: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:inputAmount:attackAmount:releaseAmount:outputAmount:)`

Initialize this delay node

``` swift
public init(
        _ input: Node,
        inputAmount: AUValue = inputAmountDef.defaultValue,
        attackAmount: AUValue = attackAmountDef.defaultValue,
        releaseAmount: AUValue = releaseAmountDef.defaultValue,
        outputAmount: AUValue = outputAmountDef.defaultValue
    ) 
```

  - attackAmount

  - releaseAmount

  - output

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

### `inputAmountDef`

Specification details for input amount

``` swift
public static let inputAmountDef 
```

### `inputAmount`

Input Amount

``` swift
@Parameter(inputAmountDef) public var inputAmount: AUValue
```

### `attackAmountDef`

Specification details for attack amount

``` swift
public static let attackAmountDef 
```

### `attackAmount`

Attack Amount

``` swift
@Parameter(attackAmountDef) public var attackAmount: AUValue
```

### `releaseAmountDef`

Specification details for release amount

``` swift
public static let releaseAmountDef 
```

### `releaseAmount`

Release Amount

``` swift
@Parameter(releaseAmountDef) public var releaseAmount: AUValue
```

### `outputAmountDef`

Specification details for output amount

``` swift
public static let outputAmountDef 
```

### `outputAmount`

Output Amount

``` swift
@Parameter(outputAmountDef) public var outputAmount: AUValue
```
