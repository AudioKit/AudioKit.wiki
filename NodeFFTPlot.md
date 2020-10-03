# NodeFFTPlot

Plot the FFT output from any node in an signal processing graph

``` swift
public class NodeFFTPlot: EZAudioPlot, EZAudioFFTDelegate
```

## Inheritance

`EZAudioFFTDelegate`, `EZAudioPlot`

## Initializers

### `init?(coder:)`

Required coder-based initialization (for use with Interface Builder)

``` swift
public required init?(coder aDecoder: NSCoder)
```

#### Parameters

  - coder: NSCoder

### `init(_:frame:bufferSize:)`

Initialize the plot with the output from a given node and optional plot size

``` swift
public init(_ input: Node, frame: CGRect = CGRect.zero, bufferSize: Int = 1_024)
```

#### Parameters

  - input: Node from which to get the plot data
  - width: Width of the view
  - height: Height of the view

## Properties

### `isConnected`

Is the FFT Plot connected to a node

``` swift
var isConnected = false
```

### `isNotConnected`

Is the FFT Plot not connected to a node

``` swift
var isNotConnected: Bool
```

### `node`

The node whose output to graph

``` swift
var node: Node
```

## Methods

### `pause()`

Pause plot

``` swift
public func pause()
```

### `resume()`

Resume plot

``` swift
public func resume()
```

### `fft(_:updatedWithFFTData:bufferSize:)`

Callback function for FFT data:​

``` swift
public func fft(_ fft: EZAudioFFT!, updatedWithFFTData fftData: UnsafeMutablePointer<Float>, bufferSize: vDSP_Length)
```

#### Parameters

  - fft: EZAudioFFT Reference
  - updatedWithFFTData: A pointer to a c-style array of floats
  - bufferSize: Number of elements in the FFT Data array

### `start()`

Start the plot

``` swift
public func start()
```
