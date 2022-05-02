# FormatConverter.Options

The conversion options, leave any property nil to adopt the value of the input file
bitRate assumes a stereo bit rate and the converter will half it for mono

``` swift
public struct Options 
```

## Initializers

### `init()`

``` swift
public init() 
```

### `init?(url:)`

Create options by parsing the contents of the url and using the audio settings
in the file

``` swift
public init?(url: URL) 
```

#### Parameters

  - url: The audio file to open and parse

### `init?(audioFile:)`

Create options by parsing the audioFile for its settings

``` swift
public init?(audioFile: AVAudioFile) 
```

#### Parameters

  - audioFile: an AVAudioFile to parse

### `init?(pcmFormat:sampleRate:bitDepth:channels:)`

Create PCM Options

``` swift
public init?(pcmFormat: String,
                     sampleRate: Double? = nil,
                     bitDepth: UInt32? = nil,
                     channels: UInt32? = nil) 
```

#### Parameters

  - pcmFormat: wav, aif, or caf
  - sampleRate: Sample Rate
  - bitDepth: Bit Depth, or bits per channel
  - channels: How many channels

## Properties

### `format`

Audio Format as a string

``` swift
public var format: String?
```

### `sampleRate`

Sample Rate in Hertz

``` swift
public var sampleRate: Double?
```

### `bitDepth`

used only with PCM data

``` swift
public var bitDepth: UInt32?
```

### `bitRate`

used only when outputting compressed audio

``` swift
public var bitRate: UInt32 = 128000 
```

### `bitDepthRule`

An option to block upsampling to a higher bit depth than the source.
default value is `.lessThanOrEqual`

``` swift
public var bitDepthRule: BitDepthRule = .lessThanOrEqual
```

### `channels`

How many channels to convert to. Typically 1 or 2

``` swift
public var channels: UInt32?
```

### `isInterleaved`

Maps to PCM Conversion format option `AVLinearPCMIsNonInterleaved`

``` swift
public var isInterleaved: Bool?
```

### `eraseFile`

Overwrite existing files, set false if you want to handle this before you call start()

``` swift
public var eraseFile: Bool = true
```
