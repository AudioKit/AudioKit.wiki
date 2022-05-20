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

### `connectionTreeDescription`

Nice printout of all the node connections

``` swift
public var connectionTreeDescription: String 
```

### `avEngine`

Internal AVAudioEngine

``` swift
public let avEngine 
```

### `mainMixerNode`

Main mixer at the end of the signal chain

``` swift
public private(set) var mainMixerNode: Mixer?
```

### `input`

Input for microphone or other device is created when this is accessed
If adjusting AudioKit.Settings, do so before setting up the microphone.
Setting the .defaultToSpeaker option in AudioKit.Settings.session.setCategory after setting up your mic
can cause the AVAudioEngine to stop running.

``` swift
public var input: InputNode? 
```

### `output`

Output node

``` swift
public var output: Node? 
```

### `inputDevices`

Enumerate the list of available input devices.

``` swift
public static var inputDevices: [Device] 
```

### `outputDevices`

Enumerate the list of available output devices.

``` swift
public static var outputDevices: [Device] 
```

### `devices`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Enumerate the list of available devices.

``` swift
public static var devices: [Device] 
```

</dd>
</dl>

### `device`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

One device for both input and output. Use aggregate devices to choose different inputs and outputs

``` swift
public var device: Device 
```

</dd>
</dl>

### `inputDevice`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

The current input device, if available.

``` swift
public var inputDevice: Device? 
```

</dd>
</dl>

### `outputDevice`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

The current output device, if available.

``` swift
public var outputDevice: Device? 
```

</dd>
</dl>

## Methods

### `rebuildGraph()`

Disconnect and reconnect every node
Use this for instance after you change AK sample rate

``` swift
public func rebuildGraph() 
```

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

### `pause()`

Pause the engine

``` swift
public func pause() 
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

### `findAudioUnit(named:)`

Find an Audio Unit on the system by name and load it.
Make sure to do this before the engine is running to avoid blocking.

``` swift
public func findAudioUnit(named: String) -> AVAudioUnit? 
```

#### Parameters

  - named: Display name of the Audio Unit

#### Returns

The Audio Unit's AVAudioUnit

### `setDevice(_:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Change the preferred output device, giving it one of the names from the list of available output.

``` swift
public func setDevice(_ output: Device) throws 
```

#### Parameters

  - output: Output device

#### Throws

Error if the device cannot be set

</dd>
</dl>

### `setInputDevice(_:)`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

Change the preferred input device, giving it one of the names from the list of available inputs.

``` swift
public static func setInputDevice(_ input: Device) throws 
```

</dd>
</dl>

### `renderToFile(_:maximumFrameCount:duration:prerender:progress:)`

Render output to an AVAudioFile for a duration.

``` swift
@available(iOS 11, macOS 10.13, tvOS 11, *)
    public func renderToFile(_ audioFile: AVAudioFile,
                             maximumFrameCount: AVAudioFrameCount = 4_096,
                             duration: Double,
                             prerender: (() -> Void)? = nil,
                             progress: ((Double) -> Void)? = nil) throws 
```

NOTE: This will NOT render sequencer content;
MIDI content will need to be recorded in real time

#### Parameters

  - audioFile: A file initialized for writing
  - maximumFrameCount: Highest frame count to render, defaults to 4096
  - duration: Duration to render, in seconds
  - prerender: Closure called before rendering starts, used to start players, set initial parameters, etc.
  - progress: Closure called while rendering, use this to fetch render progress

#### Throws

Error if render failed
