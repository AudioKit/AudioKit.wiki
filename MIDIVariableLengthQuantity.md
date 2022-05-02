# MIDIVariableLengthQuantity

MIDI Variable Length Quantity

``` swift
public struct MIDIVariableLengthQuantity 
```

## Initializers

### `init?(fromBytes:)`

Initialize from bytes

``` swift
public init?(fromBytes data: ArraySlice<MIDIByte>) 
```

#### Parameters

  - data: Array slide of MIDI Bytes

### `init?(fromBytes:)`

Initialize from array

``` swift
public init?(fromBytes data: [MIDIByte]) 
```

#### Parameters

  - data: MIDI Byte array

## Properties

### `data`

Data in bytes

``` swift
public let data: [MIDIByte]
```

### `length`

Length of the quantity

``` swift
public var length: Int 
```

### `quantity`

Quantity

``` swift
public var quantity: UInt32 
```

## Methods

### `read(bytes:)`

Read from array of MIDI Bytes

``` swift
public static func read(bytes: [MIDIByte]) -> (Int, UInt32) 
```

#### Parameters

  - bytes: Array of MIDI Bytes

#### Returns

Tuple of processed byte count and result UInt32
