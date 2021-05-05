# Extensions on AVAudioNode

## Methods

### `disconnect(input:)`

Disconnect and manage engine connections

``` swift
public func disconnect(input: AVAudioNode) 
```

### `connect(input:bus:format:)`

Make a connection without breaking other connections.

``` swift
public func connect(input: AVAudioNode, bus: Int, format: AVAudioFormat? = Settings.audioFormat) 
```
