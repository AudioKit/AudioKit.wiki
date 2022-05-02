# FFTTap

FFT Calculation for any node

``` swift
open class FFTTap: BaseTap 
```

## Inheritance

[`BaseTap`](./BaseTap)

## Nested Type Aliases

### `Handler`

Type of callback

``` swift
public typealias Handler = ([Float]) -> Void
```

## Initializers

### `init(_:bufferSize:fftValidBinCount:handler:)`

Initialize the FFT Tap

``` swift
public init(_ input: Node,
                bufferSize: UInt32 = 4096,
                fftValidBinCount: FFTValidBinCount? = nil,
                handler: @escaping Handler) 
```

#### Parameters

  - input: Node to analyze
  - bufferSize: Size of buffer to analyze
  - fftValidBinNumber: Valid fft bin count to return
  - handler: Callback to call when FFT is calculated

## Properties

### `fftData`

Array of FFT data

``` swift
open var fftData: [Float]
```

### `isNormalized`

Determines if the returned FFT data is normalized

``` swift
public var isNormalized: Bool = true
```

### `zeroPaddingFactor`

Determines the ratio of zeros padding the input of the FFT (default 0 = no padding)

``` swift
public var zeroPaddingFactor: UInt32 = 0
```

## Methods

### `doHandleTapBlock(buffer:at:)`

Override this method to handle Tap in derived class

``` swift
override open func doHandleTapBlock(buffer: AVAudioPCMBuffer, at time: AVAudioTime) 
```

#### Parameters

  - buffer: Buffer to analyze
  - time: Unused in this case

### `stop()`

Remove the tap on the input

``` swift
override public func stop() 
```
