# Toggleable

Protocol for dictating that a node can be in a started or stopped state

``` swift
public protocol Toggleable 
```

## Default Implementations

### `isPlaying`

Synonym for isStarted that may make more sense with musical instruments

``` swift
var isPlaying: Bool 
```

### `isStopped`

Antonym for isStarted

``` swift
var isStopped: Bool 
```

### `isBypassed`

Antonym for isStarted that may make more sense with effects

``` swift
var isBypassed: Bool 
```

### `play()`

Synonym to start that may more more sense with musical instruments

``` swift
func play() 
```

### `bypass()`

Synonym for stop that may make more sense with effects

``` swift
func bypass() 
```

### `isStarted`

Is node started?

``` swift
var isStarted: Bool 
```

### `start()`

Start node

``` swift
func start() 
```

### `stop()`

Stop node

``` swift
func stop() 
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
