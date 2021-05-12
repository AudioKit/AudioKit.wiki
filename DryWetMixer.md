# DryWetMixer

Balanceable Mix between two signals, usually used for a dry signal and wet signal

``` swift
public class DryWetMixer: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(_:_:balance:)`

Initialize this dry wet mixer node

``` swift
public init(_ input1: Node, _ input2: Node, balance: AUValue = balanceDef.defaultValue) 
```

#### Parameters

  - input1: 1st source
  - input2: 2nd source
  - balance: Balance Point (0 = all input1, 1 = all input2)

### `init(dry:wet:balance:)`

Initializer with dry wet labels

``` swift
public convenience init(dry: Node, wet: Node, balance: AUValue = 0.5) 
```

#### Parameters

  - dry: Input 1
  - wet: Input 2
  - balance: Balance between inputs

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

### `balanceDef`

Specification details for balance

``` swift
public static let balanceDef 
```

### `balance`

Balance between input signals

``` swift
@Parameter(balanceDef) public var balance: AUValue
```
