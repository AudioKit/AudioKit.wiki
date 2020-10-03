# AudioEngine

AudioKit's wrapper for AVAudioEngine

``` swift
public class AudioEngine
```

## Initializers

### `init()`

Empty initializer

``` swift
public init()
```

## Properties

### `avEngine`

Internal AVAudioEngine

``` swift
let avEngine
```

### `input`

Input for microphone or other device is created when this is accessed

``` swift
var input: InputNode
```

### `output`

Output node

``` swift
var output: Node?
```

### `inputDevices`

Enumerate the list of available input devices.

``` swift
var inputDevices: [Device]?
```

### `outputDevices`

Enumerate the list of available output devices.

``` swift
var outputDevices: [Device]?
```

### `devices`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Enumerate the list of available devices.

``` swift
var devices: [Device]?
```

</dd>
</dl>

### `inputDevice`

The current input device, if available.

``` swift
var inputDevice: Device?
```

Note that on macOS, this will always be the same as `outputDevice`

### `outputDevice`

The current output device, if available.

``` swift
var outputDevice: Device?
```

Note that on macOS, this will always be the same as `inputDevice`

## Methods

### `start()`

Start the engine

``` swift
public func start() throws
```

### `stop()`

Stop the engine

``` swift
public func stop()
```

### `startTest(totalDuration:)`

Start testing for a specified total duration

``` swift
public func startTest(totalDuration duration: Double) -> AVAudioPCMBuffer
```

#### Parameters

  - duration: Total duration of the entire test

#### Returns

A buffer which you can append to

### `render(duration:)`

Render audio for a specific duration

``` swift
public func render(duration: Double) -> AVAudioPCMBuffer
```

#### Parameters

  - duration: Length of time to render for

#### Returns

Buffer of rendered audio

### `setInputDevice(_:)`

Change the preferred input device, giving it one of the names from the list of available inputs.

``` swift
public static func setInputDevice(_ input: Device) throws
```

### `setOutputDevice(_:)`

Change the preferred output device, giving it one of the names from the list of available output.

``` swift
public func setOutputDevice(_ output: Device) throws
```

#### Parameters

  - output: Output device

#### Throws

Error if the device cannot be set

### `renderToFile(_:maximumFrameCount:duration:prerender:progress:)`

Render output to an AVAudioFile for a duration.

``` swift
@available(iOS 11, macOS 10.13, tvOS 11, *) public func renderToFile(_ audioFile: AVAudioFile, maximumFrameCount: AVAudioFrameCount = 4_096, duration: Double, prerender: (() -> Void)? = nil, progress: ((Double) -> Void)? = nil) throws
```

NOTE: This will NOT render sequencer content;
MIDI content will need to be recorded in real time

#### Parameters

  - audioFile: A file initialized for writing
  - duration: Duration to render, in seconds
  - prerender: Closure called before rendering starts, used to start players, set initial parameters, etc.
  - progress: Closure called while rendering, use this to fetch render progress

#### Throws

Error if render failed
