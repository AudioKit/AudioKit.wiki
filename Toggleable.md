# Toggleable

Protocol for dictating that a node can be in a started or stopped state

``` swift
public protocol Toggleable
```

## Requirements

### isStarted

Tells whether the node is processing (ie. started, playing, or active)

``` swift
var isStarted: Bool
```

### start()

Function to start, play, or activate the node, all do the same thing

``` swift
func start()
```

### stop()

Function to stop or bypass the node, both are equivalent

``` swift
func stop()
```
