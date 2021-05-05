# Shaker

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

STK Shaker

``` swift
public class Shaker: Node, AudioUnitContainer, Toggleable 
```

</dd>
</dl>

## Inheritance

[`Node`](./Node), [`AudioUnitContainer`](./AudioUnitContainer), [`Toggleable`](./Toggleable)

## Nested Type Aliases

### `AudioUnitType`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal type of audio unit for this node

``` swift
public typealias AudioUnitType = InternalAU
```

</dd>
</dl>

## Initializers

### `init()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the STK Shaker model

``` swift
public init() 
```

</dd>
</dl>

## Properties

### `ComponentDescription`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Four letter unique description "shak"

``` swift
public static let ComponentDescription 
```

</dd>
</dl>

### `internalAU`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Internal audio unit

``` swift
public private(set) var internalAU: AudioUnitType?
```

</dd>
</dl>

### `isStarted`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Tells whether the node is processing (ie. started, playing, or active)

``` swift
open var isStarted: Bool 
```

</dd>
</dl>

## Methods

### `trigger(type:amplitude:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Trigger the sound with an optional set of parameters

``` swift
public func trigger(type: ShakerType, amplitude: Double = 0.5) 
```

#### Parameters

  - type: various shaker types are supported
  - amplitude: how hard to shake

</dd>
</dl>
