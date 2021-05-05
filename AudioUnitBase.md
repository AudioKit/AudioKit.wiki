# AudioUnitBase

Base class for many AudioKit nodes

``` swift
open class AudioUnitBase: AUAudioUnit 
```

## Inheritance

`AUAudioUnit`

## Initializers

### `init(componentDescription:options:)`

Initialize with component description and options

``` swift
override public init(componentDescription: AudioComponentDescription,
                         options: AudioComponentInstantiationOptions = []) throws 
```

#### Parameters

  - componentDescription: Audio Component Description
  - options: Audio Component Instantiation Options

#### Throws

error

## Properties

### `inputBusses`

Input busses

``` swift
override public var inputBusses: AUAudioUnitBusArray 
```

### `outputBusses`

Output bus array

``` swift
override public var outputBusses: AUAudioUnitBusArray 
```

### `internalRenderBlock`

Internal render block

``` swift
override public var internalRenderBlock: AUInternalRenderBlock 
```

### `parameterTree`

Parameter tree

``` swift
override public var parameterTree: AUParameterTree? 
```

### `canProcessInPlace`

Whether the unit can process in place

``` swift
override public var canProcessInPlace: Bool 
```

### `dsp`

DSP Reference

``` swift
public private(set) var dsp: DSPRef?
```

### `isStarted`

Whether the audio unit is running

``` swift
public private(set) var isStarted: Bool = true
```

## Methods

### `allocateRenderResources()`

Allocate the render resources

``` swift
override public func allocateRenderResources() throws 
```

### `deallocateRenderResources()`

Delllocate Render Resources

``` swift
override public func deallocateRenderResources() 
```

### `reset()`

Reset the DSP

``` swift
override public func reset() 
```

### `createDSP()`

This should be overridden. All the base class does is make sure that the pointer to the DSP is invalid.

``` swift
open func createDSP() -> DSPRef? 
```

### `getParameterDefs()`

Override this to provide a list of definitions from which the `AUParameterTree` is built.

``` swift
open func getParameterDefs() -> [NodeParameterDef]? 
```

### `start()`

Start the audio unit

``` swift
public func start() 
```

### `stop()`

Stop the audio unit

``` swift
public func stop() 
```

### `trigger()`

Trigger something within the audio unit

``` swift
public func trigger() 
```

### `triggerFrequency(_:amplitude:)`

Common case of triggering something with a frequency and amplitude

``` swift
public func triggerFrequency(_ frequency: AUValue, amplitude: AUValue) 
```

#### Parameters

  - frequency: Frequency in Hertz
  - amplitude: Linear amplitude

### `setWavetable(_:index:)`

Create an array of values to use as waveforms or other things inside an audio unit

``` swift
public func setWavetable(_ wavetable: [AUValue], index: Int = 0) 
```

#### Parameters

  - wavetable: Array of float values
  - index: Optional index at which to set the table (useful for multiple waveform audio units)

### `setWavetable(data:size:index:)`

Set wave table

``` swift
public func setWavetable(data: UnsafePointer<AUValue>?, size: Int, index: Int = 0) 
```

#### Parameters

  - data: A pointer to the data
  - size: Size of the table
  - index: Index at which to set the value
