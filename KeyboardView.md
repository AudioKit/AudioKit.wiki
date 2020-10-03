# KeyboardView

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

View that displays a piano keyboard

``` swift
public class KeyboardView: NSView
```

</dd>
</dl>

## Inheritance

[`MIDIListener`](./MIDIListener), [`MIDIListener`](./MIDIListener), `NSView`, `UIView`

## Initializers

### `init(frame:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Initialize the keyboard with default info

``` swift
public override init(frame: CGRect)
```

</dd>
</dl>

### `init(width:height:firstOctave:octaveCount:polyphonic:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Initialize the keyboard

``` swift
public init(width: Int, height: Int, firstOctave: Int = 4, octaveCount: Int = 3, polyphonic: Bool = false)
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Initialization within Interface Builder

``` swift
public required init?(coder aDecoder: NSCoder)
```

</dd>
</dl>

### `init(width:height:firstOctave:octaveCount:polyphonic:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Initialize with all parameters

``` swift
public init(width: Int, height: Int, firstOctave: Int = 4, octaveCount: Int = 3, polyphonic: Bool = false)
```

#### Parameters

  - width: Horizontal size
  - height: Vertical size
  - firstOctave: Octave of left-most keys
  - octaveCount: Number of octaves to display
  - polyphonic: Should more than one key light up at a time?

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Initialize from Storyboard

``` swift
required public init?(coder aDecoder: NSCoder)
```

#### Parameters

  - aDecoder: Decoder

</dd>
</dl>

## Properties

### `octaveCount`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Number of octaves displayed at once

``` swift
var octaveCount: Int = 2
```

</dd>
</dl>

### `firstOctave`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Lowest octave displayed

``` swift
var firstOctave: Int = 4
```

</dd>
</dl>

### `topKeyHeightRatio`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Relative measure of the height of the black keys

``` swift
var topKeyHeightRatio: CGFloat = 0.55
```

</dd>
</dl>

### `whiteKeyOff`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

White key color

``` swift
var whiteKeyOff: UIColor = #colorLiteral(red: 1.000, green: 1.000, blue: 1.000, alpha: 1.000)
```

</dd>
</dl>

### `blackKeyOff`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Black key color

``` swift
var blackKeyOff: UIColor = #colorLiteral(red: 0.000, green: 0.000, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `keyOnColor`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Activated key color

``` swift
var keyOnColor: UIColor = #colorLiteral(red: 1.000, green: 0.000, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `delegate`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Class to handle user actions

``` swift
var delegate: KeyboardDelegate?
```

</dd>
</dl>

### `polyphonicMode`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Allows multiple notes to play concurrently

``` swift
var polyphonicMode = false
```

</dd>
</dl>

### `intrinsicContentSize`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Keyboard view size

``` swift
var intrinsicContentSize: CGSize
```

</dd>
</dl>

### `requiresConstraintBasedLayout`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Require constraints

``` swift
var requiresConstraintBasedLayout: Bool
```

</dd>
</dl>

### `octaveCount`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Number of octaves on the keyboard

``` swift
var octaveCount: Int = 2
```

</dd>
</dl>

### `firstOctave`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Octave number for left-most keys

``` swift
var firstOctave: Int = 4
```

</dd>
</dl>

### `topKeyHeightRatio`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

How large should the black keys be

``` swift
var topKeyHeightRatio: CGFloat = 0.55
```

</dd>
</dl>

### `whiteKeyOff`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Color of unpressed natural key (in C)

``` swift
var whiteKeyOff: NSColor = #colorLiteral(red: 1.000, green: 1.000, blue: 1.000, alpha: 1.000)
```

</dd>
</dl>

### `blackKeyOff`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Color of unpressed accidental key (in C)

``` swift
var blackKeyOff: NSColor = #colorLiteral(red: 0.000, green: 0.000, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `keyOnColor`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Color of activated key

``` swift
var keyOnColor: NSColor = #colorLiteral(red: 1.000, green: 0.000, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `topWhiteKeyOff`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Color

``` swift
var topWhiteKeyOff: NSColor = #colorLiteral(red: 1.000, green: 1.000, blue: 1.000, alpha: 0.000)
```

</dd>
</dl>

### `delegate`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Optional Keyboard delegate

``` swift
var delegate: KeyboardDelegate?
```

</dd>
</dl>

### `polyphonicMode`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Polyphonic mode

``` swift
var polyphonicMode = false
```

</dd>
</dl>

### `intrinsicContentSize`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Intrinsic content size

``` swift
var intrinsicContentSize: CGSize
```

</dd>
</dl>

## Methods

### `prepareForInterfaceBuilder()`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Set up the view for rendering in Interface Builder

``` swift
public override func prepareForInterfaceBuilder()
```

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Draw the view

``` swift
public override func draw(_ rect: CGRect)
```

</dd>
</dl>

### `touchesBegan(_:with:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Handle new touches

``` swift
public override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?)
```

</dd>
</dl>

### `touchesEnded(_:with:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Handle touches completed

``` swift
public override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?)
```

</dd>
</dl>

### `touchesMoved(_:with:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Handle moved touches

``` swift
public override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?)
```

</dd>
</dl>

### `touchesCancelled(_:with:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Handle stopped touches

``` swift
public override func touchesCancelled(_ touches: Set<UITouch>?, with event: UIEvent?)
```

</dd>
</dl>

### `programmaticNoteOn(_:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Programmatically trigger key press without calling delegate

``` swift
public func programmaticNoteOn(_ note: MIDINoteNumber)
```

</dd>
</dl>

### `programmaticNoteOff(_:)`

<dl>
<dt><code>targetEnvironment(macCatalyst) || os(iOS)</code></dt>
<dd>

Programatically remove key press without calling delegate

``` swift
public func programmaticNoteOff(_ note: MIDINoteNumber)
```

Note: you can programmatically 'release' a note that has been pressed
manually, but in such a case, the delegate.noteOff() will not be called
when the finger is removed

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Draw keyboard

``` swift
override public func draw(_ dirtyRect: NSRect)
```

#### Parameters

  - dirtyRect: Rectangle to draw into

</dd>
</dl>

### `prepareForInterfaceBuilder()`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Story board rendering

``` swift
override public func prepareForInterfaceBuilder()
```

</dd>
</dl>

### `getNoteName(note:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

Get note name or spelling

``` swift
public func getNoteName(note: Int) -> String
```

#### Parameters

  - note: MIDI Note Number as an Integer

#### Returns

Spelling

</dd>
</dl>

### `mouseDown(with:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

React to mouse down

``` swift
override public func mouseDown(with event: NSEvent)
```

#### Parameters

  - event: Click event

</dd>
</dl>

### `mouseUp(with:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

React to mouse up

``` swift
override public func mouseUp(with event: NSEvent)
```

#### Parameters

  - event: Click event

</dd>
</dl>

### `mouseDragged(with:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

React to mouse dragging

``` swift
override public func mouseDragged(with event: NSEvent)
```

#### Parameters

  - event: Drage event

</dd>
</dl>

### `receivedMIDINoteOn(noteNumber:velocity:channel:portID:offset:)`

Receive the MIDI note on event

``` swift
public func receivedMIDINoteOn(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - noteNumber: MIDI Note number of activated note
  - velocity: MIDI Velocity (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDINoteOff(noteNumber:velocity:channel:portID:offset:)`

Receive the MIDI note off event

``` swift
public func receivedMIDINoteOff(noteNumber: MIDINoteNumber, velocity: MIDIVelocity, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - noteNumber: MIDI Note number of released note
  - velocity: MIDI Velocity (0-127) usually speed of release, often 0.
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDIController(_:value:channel:portID:offset:)`

Receive a generic controller value

``` swift
public func receivedMIDIController(_ controller: MIDIByte, value: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - controller: MIDI Controller Number
  - value: Value of this controller
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDIAftertouch(noteNumber:pressure:channel:portID:offset:)`

Receive single note based aftertouch event

``` swift
public func receivedMIDIAftertouch(noteNumber: MIDINoteNumber, pressure: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - noteNumber: Note number of touched note
  - pressure: Pressure applied to the note (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDIAftertouch(_:channel:portID:offset:)`

Receive global aftertouch

``` swift
public func receivedMIDIAftertouch(_ pressure: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - pressure: Pressure applied (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDIPitchWheel(_:channel:portID:offset:)`

Receive pitch wheel value

``` swift
public func receivedMIDIPitchWheel(_ pitchWheelValue: MIDIWord, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - pitchWheelValue: MIDI Pitch Wheel Value (0-16383)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDIProgramChange(_:channel:portID:offset:)`

Receive program change

``` swift
public func receivedMIDIProgramChange(_ program: MIDIByte, channel: MIDIChannel, portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

#### Parameters

  - program: MIDI Program Value (0-127)
  - channel: MIDI Channel (1-16)
  - portID: MIDI Unique Port ID
  - offset: the offset in samples that this event occurs in the buffer

### `receivedMIDISystemCommand(_:portID:offset:)`

Receive a MIDI system command (such as clock, SysEx, etc)

``` swift
public func receivedMIDISystemCommand(_ data: [MIDIByte], portID: MIDIUniqueID?, offset: MIDITimeStamp)
```

  - data:       Array of integers

  - portID:     MIDI Unique Port ID

  - offset:     the offset in samples that this event occurs in the buffer

### `receivedMIDISetupChange()`

MIDI Setup has changed

``` swift
public func receivedMIDISetupChange()
```

### `receivedMIDIPropertyChange(propertyChangeInfo:)`

MIDI Object Property has changed

``` swift
public func receivedMIDIPropertyChange(propertyChangeInfo: MIDIObjectPropertyChangeNotification)
```

### `receivedMIDINotification(notification:)`

Generic MIDI Notification

``` swift
public func receivedMIDINotification(notification: MIDINotification)
```
