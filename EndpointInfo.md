# EndpointInfo

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Information about a MIDI Endpoint

``` swift
public struct EndpointInfo: Hashable, Codable 
```

</dd>
</dl>

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(name:displayName:model:manufacturer:image:driverOwner:midiUniqueID:midiEndpointRef:midiPortRef:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize this endpoint

``` swift
public init(name: String,
                displayName: String,
                model: String,
                manufacturer: String,
                image: String,
                driverOwner: String,
                midiUniqueID: MIDIUniqueID,
                midiEndpointRef: MIDIEndpointRef,
                midiPortRef: MIDIPortRef? = nil ) 
```

#### Parameters

  - name: Unique name
  - displayName: Display Name
  - model: Model description
  - manufacturer: Manufacturer description
  - image: Image
  - driverOwner: Driver owner descriptions
  - midiUniqueID: MIDI Unique ID
  - midiEndpointRef: MIDI Endpoint reference
  - midiPortRef: MIDI Port Reference

</dd>
</dl>

## Properties

### `name`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Unique name

``` swift
public var name = ""
```

</dd>
</dl>

### `displayName`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Display name

``` swift
public var displayName = ""
```

</dd>
</dl>

### `model`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Model information

``` swift
public var model = ""
```

</dd>
</dl>

### `manufacturer`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Manufacturer

``` swift
public var manufacturer = ""
```

</dd>
</dl>

### `image`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Image?

``` swift
public var image = ""
```

</dd>
</dl>

### `driverOwner`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Driver Owner

``` swift
public var driverOwner = ""
```

</dd>
</dl>

### `midiUniqueID`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDIUniqueID

``` swift
public var midiUniqueID: MIDIUniqueID
```

</dd>
</dl>

### `midiEndpointRef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDIEndpointRef

``` swift
public var midiEndpointRef: MIDIEndpointRef
```

</dd>
</dl>

### `midiPortRef`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDIPortRef (this will be set|unset when input|output open|close)

``` swift
public var midiPortRef: MIDIPortRef?
```

</dd>
</dl>

## Methods

### `hash(into:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Conform to hashable

``` swift
public func hash(into hasher: inout Hasher) 
```

#### Parameters

  - hasher: Hasher to use

</dd>
</dl>

## Operators

### `==`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equatable

``` swift
public static func == (lhs: EndpointInfo, rhs: EndpointInfo) -> Bool 
```

</dd>
</dl>
