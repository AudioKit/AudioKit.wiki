# Device

Wrapper for audio device selection

``` swift
public struct Device: Equatable, Hashable
```

## Inheritance

`CustomDebugStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(name:deviceID:dataSource:)`

Initialize the device

``` swift
public init(name: String, deviceID: DeviceID, dataSource: String = "")
```

#### Parameters

  - name: The human-readable name for the device.
  - deviceID: The device identifier.
  - dataSource: String describing data source

### `init(deviceID:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Initialize the device

``` swift
public init(deviceID: DeviceID)
```

#### Parameters

  - deviceID: DeviceID

</dd>
</dl>

### `init(portDescription:)`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Initialize the device

``` swift
public init(portDescription: AVAudioSessionPortDescription)
```

#### Parameters

  - portDescription: A port description object that describes a single input or output port associated with an audio route.

</dd>
</dl>

## Properties

### `name`

The human-readable name for the device.

``` swift
var name: String
```

### `nInputChannels`

Number of input channels

``` swift
var nInputChannels: Int?
```

### `nOutputChannels`

Number of output channels

``` swift
var nOutputChannels: Int?
```

### `deviceID`

The device identifier.

``` swift
var deviceID: DeviceID
```

### `debugDescription`

Printout for debug

``` swift
var debugDescription: String
```
