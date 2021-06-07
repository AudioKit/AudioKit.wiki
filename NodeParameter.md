# NodeParameter

NodeParameter wraps AUParameter in a user-friendly interface and adds some AudioKit-specific functionality.
New version for use with Parameter property wrapper.

``` swift
public class NodeParameter 
```

## Initializers

### `init(_:)`

Initial with definition

``` swift
public init(_ def: NodeParameterDef) 
```

#### Parameters

  - def: Node parameter definition

## Properties

### `avAudioNode`

``` swift
public private(set) var avAudioNode: AVAudioNode!
```

### `parameter`

AU Parameter that this wraps

``` swift
public private(set) var parameter: AUParameter!
```

### `def`

Definition.

``` swift
public var def: NodeParameterDef
```

### `value`

Value of the parameter

``` swift
public var value: AUValue 
```

### `boolValue`

Boolean values for parameters

``` swift
public var boolValue: Bool 
```

### `minValue`

Minimum value

``` swift
public var minValue: AUValue 
```

### `maxValue`

Maximum value

``` swift
public var maxValue: AUValue 
```

### `range`

Value range

``` swift
public var range: ClosedRange<AUValue> 
```

### `renderObserverToken`

``` swift
public var renderObserverToken: Int?
```

## Methods

### `ramp(to:duration:delay:)`

Automate to a new value using a ramp.

``` swift
public func ramp(to value: AUValue, duration: Float, delay: Float = 0) 
```

### `recordAutomation(callback:)`

Records automation for this parameter.

``` swift
public func recordAutomation(callback: @escaping (AUParameterAutomationEvent) -> Void) 
```

#### Parameters

  - callback: Called on the main queue for each parameter event.

### `stopRecording()`

Stop calling the function passed to `recordAutomation`

``` swift
public func stopRecording() 
```

### `associate(with:)`

Helper function to attach the parameter to the appropriate tree

``` swift
public func associate(with avAudioNode: AVAudioNode) 
```

#### Parameters

  - avAudioNode: AVAudioUnit to associate with

### `associate(with:parameter:)`

Helper function to attach the parameter to the appropriate tree

``` swift
public func associate(with avAudioNode: AVAudioNode, parameter: AUParameter) 
```

#### Parameters

  - avAudioNode: AVAudioUnit to associate with
  - parameter: Parameter to associate

### `beginTouch(value:)`

Sends a .touch event to the parameter automation observer, beginning automation recording if
enabled in ParameterAutomation.
A value may be passed as the initial automation value. The current value is used if none is passed.

``` swift
public func beginTouch(value: AUValue? = nil) 
```

#### Parameters

  - value: Initial value

### `endTouch(value:)`

Sends a .release event to the parameter observation observer, ending any automation recording.
A value may be passed as the final automation value. The current value is used if none is passed.

``` swift
public func endTouch(value: AUValue? = nil) 
```

#### Parameters

  - value: Final value

### `automate(events:startTime:)`

Begin automation of the parameter.

``` swift
public func automate(events: [AutomationEvent], startTime: AVAudioTime? = nil) 
```

If `startTime` is nil, the automation will be scheduled as soon as possible.

#### Parameters

  - events: automation curve
  - startTime: optional time to start automation

### `stopAutomation()`

Stop automation

``` swift
public func stopAutomation() 
```

### `ramp(from:to:duration:)`

Ramp from a source value (which is ramped to over 20ms) to a target value

``` swift
public func ramp(from start: AUValue, to target: AUValue, duration: Float) 
```

#### Parameters

  - start: initial value
  - target: destination value
  - duration: duration to ramp to the target value in seconds
