# FormatConverter

FormatConverter wraps the more complex AVFoundation and CoreAudio audio conversions in an easy to use format.

``` swift
open class FormatConverter: NSObject
```

``` 
let options = FormatConverter.Options()
// any options left nil will assume the value of the input file
options.format = "wav"
options.sampleRate == 48000
options.bitDepth = 24

let converter = FormatConverter(inputURL: oldURL, outputURL: newURL, options: options)
converter.start { error in
// check to see if error isn't nil, otherwise you're good
})
```

## Inheritance

`NSObject`

## Nested Type Aliases

### `FormatConverterCallback`

FormatConverterCallback is the callback format for start()

``` swift
public typealias FormatConverterCallback = (_ error: Error?) -> Void
```

#### Parameters

  - Parameter: error This will contain one parameter of type Error which is nil if the conversion was successful.

## Initializers

### `init(inputURL:outputURL:options:)`

Initialize with input, output and options

``` swift
public init(inputURL: URL, outputURL: URL, options: Options? = nil)
```

#### Parameters

  - inputURL: Input URL
  - outputURL: Output URL
  - options: Format conversion options

## Properties

### `outputFormats`

Formats that this class can write

``` swift
let outputFormats = ["wav", "aif", "caf", "m4a"]
```

### `inputFormats`

Formats that this class can read

``` swift
let inputFormats = FormatConverter.outputFormats + [
        "mp3",
        "snd",
        "au",
        "sd2",
        "aif",
        "aiff",
        "aifc",
        "aac",
        "mp4",
        "m4v",
        "mov",
        "" // allow files with no extension. convertToPCM can still read the type
    ]
```

### `inputURL`

URL of the input

``` swift
var inputURL: URL?
```

### `outputURL`

URL of the output

``` swift
var outputURL: URL?
```

### `options`

Format conversion ptions

``` swift
var options: Options?
```

## Methods

### `start(completionHandler:)`

The entry point for file conversion

``` swift
public func start(completionHandler: FormatConverterCallback? = nil)
```

#### Parameters

  - completionHandler: the callback that will be triggered when process has completed.
