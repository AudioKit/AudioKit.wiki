# CallbackLoop

Class to handle updating via CADisplayLink

``` swift
public class CallbackLoop: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init(every:handler:)`

Repeat this loop at a given period with a code block

``` swift
public init(every period: Double, handler: @escaping () -> Void) 
```

#### Parameters

  - period: Interval between block executions
  - handler: Code block to execute

### `init(frequency:handler:)`

Repeat this loop at a given frequency with a code block

``` swift
public init(frequency: Double, handler: @escaping () -> Void) 
```

#### Parameters

  - frequency: Frequency of block executions in Hz
  - handler: Code block to execute

## Properties

### `duration`

Period of loop in seconds

``` swift
public var duration = 1.0
```

### `frequency`

Frequency of callbacks in Hertz

``` swift
public var frequency: Double 
```

## Methods

### `start()`

Start the loop

``` swift
public func start() 
```

### `stop()`

Stop the loop

``` swift
public func stop() 
```
