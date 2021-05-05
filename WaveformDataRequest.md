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

### `getDataAsync(with:queue:completionHandler:)`

will be returned on the queue you pass in or the global queue

``` swift
public func getDataAsync(with samplesPerPixel: Int,
                             queue: DispatchQueue = DispatchQueue.global(qos: .userInitiated),
                             completionHandler: @escaping ((FloatChannelData?) -> Void)) 
```

### `getData(with:)`

Get waveform data

``` swift
public func getData(with samplesPerPixel: Int) -> FloatChannelData? 
```

#### Parameters

  - samplesPerPixel: Number of samples you want per point

#### Returns

An array of arry of floats, one for each channel

### `cancel()`

Abort getting the waveform data

``` swift
public func cancel() 
```
