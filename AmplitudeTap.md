# AmplitudeTap

Tap to do amplitude analysis on any node.
start() will add the tap, and stop() will remove it.

``` swift
public class AmplitudeTap: BaseTap 
```

## Inheritance

[`BaseTap`](./BaseTap)

## Initializers

### `init(_:bufferSize:stereoMode:analysisMode:handler:)`

Initialize the amplitude

``` swift
public init(_ input: Node,
                bufferSize: UInt32 = 1_024,
                stereoMode: StereoMode = .center,
                analysisMode: AnalysisMode = .rms,
                handler: @escaping (Float) -> Void = { _ in }) 
```

#### Parameters

  - input: Node to analyze
  - bufferSize: Size of buffer to analyze
  - stereoMode: left, right, or average returned amplitudes
  - analysisMode: rms or peak returned amplitudes
  - handler: Code to call with new amplitudes

## Properties

### `amplitude`

Detected amplitude (average of left and right channels)

``` swift
public var amplitude: Float 
```

### `leftAmplitude`

Detected left channel amplitude

``` swift
public var leftAmplitude: Float 
```

### `rightAmplitude`

Detected right channel amplitude

``` swift
public var rightAmplitude: Float 
```

### `stereoMode`

Determines if the returned amplitude value is the left, right, or average of the two

``` swift
public var stereoMode: StereoMode = .center
```

### `analysisMode`

Determines if the returned amplitude value is the rms or peak value

``` swift
public var analysisMode: AnalysisMode = .rms
```

## Methods

### `doHandleTapBlock(buffer:at:)`

Override this method to handle Tap in derived class

``` swift
override public func doHandleTapBlock(buffer: AVAudioPCMBuffer, at time: AVAudioTime) 
```

#### Parameters

  - buffer: Buffer to analyze
  - time: Unused in this case

### `stop()`

Remove the tap on the input

``` swift
override public func stop() 
```
