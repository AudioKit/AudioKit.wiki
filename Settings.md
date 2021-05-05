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
public static var audioFormat = defaultAudioFormat 
```

</dd>
</dl>

### `allowHapticsAndSystemSoundsDuringRecording`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Whether haptics and system sounds are played while a microphone is setup or recording is active

``` swift
public static var allowHapticsAndSystemSoundsDuringRecording: Bool = false 
```

</dd>
</dl>

### `disableAVAudioSessionCategoryManagement`

<dl>
<dt><code>!os(macOS)</code></dt>
<dd>

Enable AudioKit AVAudioSession Category Management

``` swift
public static var disableAVAudioSessionCategoryManagement: Bool = false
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
public static var ioBufferDuration: Double 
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
public static let appSupportsBackgroundAudio = (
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
public static let session 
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
public static var headPhonesPlugged: Bool 
```

</dd>
</dl>

### `audioFormat`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Global audio format AudioKit will default to for new objects and connections

``` swift
public static var audioFormat = defaultAudioFormat
```

</dd>
</dl>

### `defaultAudioFormat`

Defaul t audio format

``` swift
public static let defaultAudioFormat = AVAudioFormat(standardFormatWithSampleRate: 44_100,
                                                         channels: 2) ?? AVAudioFormat()
```

### `sampleRate`

The sample rate in Hertz, default is 44100 kHz. Set a new audioFormat if you want to change this value.
See audioFormat. This is the format that is used for node connections.

``` swift
public static var sampleRate: Double 
```

### `channelCount`

Number of audio channels:​ 2 for stereo, 1 for mono

``` swift
public static var channelCount: UInt32 
```

### `bufferLength`

AudioKit buffer length is set using Settings.bufferLength
default is .VeryLong for a buffer set to 2 power 10 = 1024 samples (232 ms)

``` swift
public static var bufferLength: BufferLength = .veryLong
```

### `recordingBufferLength`

AudioKit recording buffer length is set using Settings.BufferLength
default is .VeryLong for a buffer set to 2 power 10 = 1024 samples (232 ms)
in Apple's doc :​ "The requested size of the incoming buffers. The implementation may choose another size."
So setting this value may have no effect (depending on the hardware device ?)

``` swift
public static var recordingBufferLength: BufferLength = .veryLong
```

### `fixTruncatedRecordings`

If set to true, Recording will stop after some delay to compensate
latency between time recording is stopped and time it is written to file
If set to false (the default value) , stopping record will be immediate,
even if the last audio frames haven't been recorded to file yet.

``` swift
public static var fixTruncatedRecordings = false
```

### `enableLogging`

Turn on or off AudioKit logging

``` swift
public static var enableLogging: Bool = true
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
public static func setSession(category: SessionCategory,
                                      with options: AVAudioSession.CategoryOptions = []) throws 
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
