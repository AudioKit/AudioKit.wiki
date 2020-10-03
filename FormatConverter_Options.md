# FormatConverter.Options

The conversion options, leave nil to adopt the value of the input file

``` swift
public struct Options
```

## Initializers

### `init()`

Empty initializer

``` swift
public init()
```

### `init?(url:)`

Initialize with URL

``` swift
public init?(url: URL)
```

#### Parameters

  - url: URL for the file ot read

### `init?(audioFile:)`

Initialize with a file

``` swift
public init?(audioFile: AVAudioFile)
```

#### Parameters

  - audioFile: Audio file to load

## Properties

### `format`

String format

``` swift
var format: String?
```

### `sampleRate`

Sample Rate

``` swift
var sampleRate: Double?
```

### `bitDepth`

Bit depth, used only with PCM data

``` swift
var bitDepth: UInt32?
```

### `bitRate`

Bit rate, used only when outputting compressed m4a from PCM - convertAsset()

``` swift
var bitRate: UInt32 = 128_000
```

### `channels`

Channel count

``` swift
var channels: UInt32?
```

### `isInterleaved`

Is the format interleaved

``` swift
var isInterleaved: Bool?
```

### `eraseFile`

overwrite existing files, set false if you want to handle this before you call start()

``` swift
var eraseFile: Bool = true
```
