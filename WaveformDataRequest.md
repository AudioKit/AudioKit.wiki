# WaveformDataRequest

Request to get data out of an audio file

``` swift
public class WaveformDataRequest 
```

## Initializers

### `init(audioFile:)`

Initialize with audio file

``` swift
public init(audioFile: AVAudioFile) 
```

#### Parameters

  - audioFile: AVAudioFile to start with

### `init(url:)`

Initialize with URL

``` swift
public init(url: URL) throws 
```

#### Parameters

  - url: URL of audio file

#### Throws

Error if URL doesn't point to an audio file

## Properties

### `audioFile`

Audio file get data from

``` swift
public private(set) var audioFile: AVAudioFile?
```

### `abortGetWaveformData`

Should we abort the wave formadata

``` swift
public var abortGetWaveformData: Bool 
```

## Methods

### `getDataAsync(with:offset:length:queue:completionHandler:)`

Get waveform data asynchronously

``` swift
public func getDataAsync(with samplesPerPixel: Int,
                             offset: Int? = 0,
                             length: UInt? = nil,
                             queue: DispatchQueue = DispatchQueue.global(qos: .userInitiated),
                             completionHandler: @escaping ((FloatChannelData?) -> Void)) 
```

#### Parameters

  - samplesPerPixel: Number of samples you want per point
  - offset: optional start offset to retrieve samples (default 0 : from 0, nil or minus : from currentFrame)
  - length: optional length of retrieve samples (default is full length or remains)
  - queue: Optional distpatch Queue to  use, defaults to global user initiated queue
  - completionHandler: Code to call when the process is done

### `getData(with:offset:length:)`

Get waveform data

``` swift
public func getData(with samplesPerPixel: Int,
                        offset: Int? = 0,
                        length: UInt? = nil) -> FloatChannelData? 
```

#### Parameters

  - samplesPerPixel: Number of samples you want per point
  - offset: optional start offset to retrieve samples (default 0 : from 0, nil or minus : from currentFrame)
  - length: optional length of retrieve samples (default is full length or remains)

#### Returns

An array of arry of floats, one for each channel

### `cancel()`

Abort getting the waveform data

``` swift
public func cancel() 
```
