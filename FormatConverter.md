# FormatConverter

FormatConverter wraps the more complex AVFoundation and CoreAudio audio conversions in an easy to use format.

``` swift
public class FormatConverter 
```

``` swift
let options = FormatConverter.Options()

// any options left nil will adopt the value of the input file
options.format = "wav"
options.sampleRate = 48000
options.bitDepth = 24

let converter = FormatConverter(inputURL: oldURL, outputURL: newURL, options: options)

converter.start { error in
   // the error will be nil on success
}
```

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

init with input, output and options - then start()

``` swift
public init(inputURL: URL,
                outputURL: URL,
                options: Options? = nil) 
```

## Properties

### `inputURL`

The source audio file

``` swift
public var inputURL: URL?
```

### `outputURL`

The audio file to be created after conversion

``` swift
public var outputURL: URL?
```

### `options`

Options for conversion

``` swift
public var options: Options?
```

### `outputFormats`

Formats that this class can write

``` swift
public static let outputFormats = ["wav", "aif", "caf", "m4a"]
```

### `defaultOutputFormat`

``` swift
public static let defaultOutputFormat = "wav"
```

### `inputFormats`

Formats that this class can read

``` swift
public static let inputFormats = FormatConverter.outputFormats + [
        "mp3", "snd", "au", "sd2",
        "aif", "aiff", "aifc", "aac",
        "mp4", "m4v", "mov", "ts",
        "", // allow files with no extension. convertToPCM can still read the type
    ]
```

## Methods

### `isPCM(url:ignorePathExtension:)`

Is this file a PCM file?

``` swift
public class func isPCM(url: URL, ignorePathExtension: Bool = false) -> Bool? 
```

#### Parameters

  - url: The URL to parse
  - ignorePathExtension: Do a deep parse rather than rely on the path extension

#### Returns

Bool or nil if it couldn't be determined

### `isCompressed(url:ignorePathExtension:)`

Compressed format or not

``` swift
public class func isCompressed(url: URL, ignorePathExtension: Bool = false) -> Bool? 
```

### `start(completionHandler:)`

The entry point for file conversion

``` swift
public func start(completionHandler: FormatConverterCallback? = nil) 
```

#### Parameters

  - completionHandler: the callback that will be triggered when process has completed.
