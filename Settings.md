# Settings

Global settings for AudioKit

``` swift
public class Settings: NSObject
```

## Inheritance

`NSObject`

## Properties

### `audioFormat`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Global audio format AudioKit will default to for new objects and connections

``` swift
var audioFormat = defaultAudioFormat
```

</dd>
</dl>

### `allowHapticsAndSystemSoundsDuringRecording`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether haptics and system sounds are played while a microphone is setup or recording is active

``` swift
var allowHapticsAndSystemSoundsDuringRecording: Bool = false
```

</dd>
</dl>

### `disableAVAudioSessionCategoryManagement`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Enable AudioKit AVAudioSession Category Management

``` swift
var disableAVAudioSessionCategoryManagement: Bool = false
```

</dd>
</dl>

### `disableAudioSessionDeactivationOnStop`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

If set to true, AudioKit will not deactivate the AVAudioSession when stopping

``` swift
var disableAudioSessionDeactivationOnStop: Bool = false
```

</dd>
</dl>

### `enableRouteChangeHandling`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

If set to false, AudioKit will not handle the AVAudioSession route change
notification (AVAudioSessionRouteChange) and will not restart the AVAudioEngine
instance when such notifications are posted. The developer can instead subscribe
to these notifications and restart AudioKit after rebuilding their audio chain.

``` swift
var enableRouteChangeHandling: Bool = true
```

</dd>
</dl>

### `playbackWhileMuted`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether to allow audio playback to override the mute setting

``` swift
var playbackWhileMuted: Bool = false
```

</dd>
</dl>

### `mixWithOthers`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether we will allow our audio to mix with other applications

``` swift
var mixWithOthers: Bool = true
```

</dd>
</dl>

### `defaultToSpeaker`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether to output to the speaker (rather than receiver) when audio input is enabled

``` swift
var defaultToSpeaker: Bool = false
```

</dd>
</dl>

### `useBluetooth`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether to use bluetooth when audio input is enabled

``` swift
var useBluetooth: Bool = false
```

</dd>
</dl>

### `allowAirPlay`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether AirPlay is enabled when audio input is enabled

``` swift
var allowAirPlay: Bool = false
```

</dd>
</dl>

### `bluetoothOptions`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Additional control over the options to use for bluetooth

``` swift
var bluetoothOptions: AVAudioSession.CategoryOptions = []
```

</dd>
</dl>

### `enableEchoCancellation`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Enable / disable voice processing (echo canellation)

``` swift
var enableEchoCancellation: Bool = false
```

</dd>
</dl>

### `ioBufferDuration`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

The hardware ioBufferDuration. Setting this will request the new value, getting
will query the hardware.

``` swift
var ioBufferDuration: Double
```

</dd>
</dl>

### `appSupportsBackgroundAudio`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Checks the application's info.plist to see if UIBackgroundModes includes "audio".
If background audio is supported then the system will allow the AVAudioEngine to start even if
the app is in, or entering, a background state. This can help prevent a potential crash
(AVAudioSessionErrorCodeCannotStartPlaying aka error code 561015905) when a route/category change causes
AudioEngine to attempt to start while the app is not active and background audio is not supported.

``` swift
let appSupportsBackgroundAudio = (
            Bundle.main.infoDictionary?["UIBackgroundModes"] as? [String])?.contains("audio") ?? false
```

</dd>
</dl>

### `session`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Shortcut for AVAudioSession.sharedInstance()

``` swift
let session
```

</dd>
</dl>

### `headPhonesPlugged`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Checks if headphones are connected
Returns true if headPhones are connected, otherwise return false

``` swift
var headPhonesPlugged: Bool
```

</dd>
</dl>

### `audioFormat`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Global audio format AudioKit will default to for new objects and connections

``` swift
var audioFormat = defaultAudioFormat
```

</dd>
</dl>

### `defaultAudioFormat`

Defaul t audio format

``` swift
let defaultAudioFormat = AVAudioFormat(standardFormatWithSampleRate: 44_100,
                                                         channels: 2) ?? AVAudioFormat()
```

### `sampleRate`

The sample rate in Hertz, default is 44100 kHz. Set a new audioFormat if you want to change this value.
See audioFormat. This is the format that is used for node connections.

``` swift
var sampleRate: Double
```

### `channelCount`

Number of audio channels:​ 2 for stereo, 1 for mono

``` swift
var channelCount: UInt32
```

### `audioInputEnabled`

Whether we should be listening to audio input (microphone)

``` swift
var audioInputEnabled: Bool = false
```

### `notificationsEnabled`

Allows AudioKit to send Notifications

``` swift
var notificationsEnabled: Bool = false
```

### `bufferLength`

AudioKit buffer length is set using Settings.bufferLength
default is .VeryLong for a buffer set to 2 power 10 = 1024 samples (232 ms)

``` swift
var bufferLength: BufferLength = .veryLong
```

### `recordingBufferLength`

AudioKit recording buffer length is set using Settings.BufferLength
default is .VeryLong for a buffer set to 2 power 10 = 1024 samples (232 ms)
in Apple's doc :​ "The requested size of the incoming buffers. The implementation may choose another size."
So setting this value may have no effect (depending on the hardware device ?)

``` swift
var recordingBufferLength: BufferLength = .veryLong
```

### `fixTruncatedRecordings`

If set to true, Recording will stop after some delay to compensate
latency between time recording is stopped and time it is written to file
If set to false (the default value) , stopping record will be immediate,
even if the last audio frames haven't been recorded to file yet.

``` swift
var fixTruncatedRecordings = false
```

### `enableLogging`

Turn on or off AudioKit logging

``` swift
var enableLogging: Bool = true
```

### `enableConfigurationChangeHandling`

If set to false, AudioKit will not handle the AVAudioSession category change
notification (AVAudioEngineConfigurationChange) and will not restart the AVAudioEngine
instance when such notifications are posted. The developer can instead subscribe
to these notifications and restart AudioKit after rebuiling their audio chain.

``` swift
var enableConfigurationChangeHandling: Bool = true
```

## Methods

### `setSession(category:options:)`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Convenience method accessible from Objective-C

``` swift
public static func setSession(category: SessionCategory, options: UInt) throws
```

</dd>
</dl>

### `setSession(category:with:)`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Set the audio session type

``` swift
public static func setSession(category: SessionCategory, with options: AVAudioSession.CategoryOptions = []) throws
```

</dd>
</dl>

### `computedSessionCategory()`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Computed Session Category

``` swift
public static func computedSessionCategory() -> SessionCategory
```

</dd>
</dl>

### `computedSessionOptions()`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Computed Session Options

``` swift
public static func computedSessionOptions() -> AVAudioSession.CategoryOptions
```

</dd>
</dl>

### `getIOBufferDuration(engine:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

The hardware ioBufferDuration. Setting this will request the new value, getting
will query the hardware.

``` swift
public static func getIOBufferDuration(engine: AVAudioEngine) -> Double
```

</dd>
</dl>
