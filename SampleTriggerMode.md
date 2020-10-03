# SampleTriggerMode

Type of triggering to use

``` swift
public enum SampleTriggerMode
```

## Inheritance

`String`

## Enumeration Cases

### `Hold`

Hold - play the sample on note on, and stop the sample on note-off

``` swift
case Hold
```

### `Trigger`

Trigger - play the sample on note on, ignore note-off

``` swift
case Trigger
```

### `Loop`

Loop - play the sample on note on, loop the sample playback until note-off received

``` swift
case Loop
```

### `Repeat`

Repeat - useful for 'note-repeat' type applications. Works with a sequencer to repeat note at intervals

``` swift
case Repeat
```
