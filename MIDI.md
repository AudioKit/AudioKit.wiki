# MIDI

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI input and output handler

``` swift
public class MIDI 
```

</dd>
</dl>

## Initializers

### `init()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the MIDI system

``` swift
public init() 
```

</dd>
</dl>

## Properties

### `inputUIDs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of input source unique ids

``` swift
public var inputUIDs: [MIDIUniqueID] 
```

</dd>
</dl>

### `inputNames`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of input source names

``` swift
public var inputNames: [String] 
```

</dd>
</dl>

### `inputRefs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of input source endpoint references

``` swift
public var inputRefs: [MIDIEndpointRef] 
```

</dd>
</dl>

### `destinationUIDs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of destination unique ids

``` swift
public var destinationUIDs: [MIDIUniqueID] 
```

</dd>
</dl>

### `destinationNames`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of destination names

``` swift
public var destinationNames: [String] 
```

</dd>
</dl>

### `destinationRefs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of destination endpoint references

``` swift
public var destinationRefs: [MIDIEndpointRef] 
```

</dd>
</dl>

### `virtualInputUIDs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of virtual input ids

``` swift
public var virtualInputUIDs: [MIDIUniqueID] 
```

</dd>
</dl>

### `virtualInputNames`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of virtual input names

``` swift
public var virtualInputNames: [String] 
```

</dd>
</dl>

### `virtualOutputUIDs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of virtual output ids

``` swift
public var virtualOutputUIDs: [MIDIUniqueID] 
```

</dd>
</dl>

### `virtualOutputNames`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of virtual output names

``` swift
public var virtualOutputNames: [String] 
```

</dd>
</dl>

### `sharedInstance`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Shared singleton

``` swift
public static var sharedInstance 
```

</dd>
</dl>

### `client`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Client Reference

``` swift
public var client 
```

</dd>
</dl>

### `inputPorts`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of MIDI In ports

``` swift
public var inputPorts 
```

</dd>
</dl>

### `virtualInputs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of Virtual MIDI Input destination

``` swift
public var virtualInputs = [MIDIPortRef()]
```

</dd>
</dl>

### `outputPort`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

MIDI Out Port Reference

``` swift
public var outputPort 
```

</dd>
</dl>

### `virtualOutputs`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of Virtual MIDI output

``` swift
public var virtualOutputs = [MIDIPortRef()]
```

</dd>
</dl>

### `endpoints`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of MIDI Endpoints

``` swift
public var endpoints 
```

</dd>
</dl>

### `listeners`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of all listeners

``` swift
public var listeners 
```

</dd>
</dl>

### `transformers`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of all transformers

``` swift
public var transformers 
```

</dd>
</dl>

### `destinationInfos`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Destinations

``` swift
public var destinationInfos: [EndpointInfo] 
```

</dd>
</dl>

### `inputInfos`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Inputs

``` swift
public var inputInfos: [EndpointInfo] 
```

</dd>
</dl>

### `virtualOutputInfos`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Virtual Outputs

``` swift
public var virtualOutputInfos: [EndpointInfo] 
```

</dd>
</dl>

### `virtualInputInfos`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Virtual Inputs

``` swift
public var virtualInputInfos: [EndpointInfo] 
```

</dd>
</dl>

## Methods

### `addListener(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a listener

``` swift
public func addListener(_ listener: MIDIListener) 
```

#### Parameters

  - listener: MIDI Listener

</dd>
</dl>

### `removeListener(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

REmove a listener

``` swift
public func removeListener(_ listener: MIDIListener) 
```

#### Parameters

  - listener: MIDI Listener

</dd>
</dl>

### `clearListeners()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove all listeners

``` swift
public func clearListeners() 
```

</dd>
</dl>

### `addTransformer(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a transformer to the transformers list

``` swift
public func addTransformer(_ transformer: MIDITransformer) 
```

#### Parameters

  - transformer: MIDI Transformer

</dd>
</dl>

### `removeTransformer(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove a transformer from the transformers list

``` swift
public func removeTransformer(_ transformer: MIDITransformer) 
```

#### Parameters

  - transformer: MIDI Transformer

</dd>
</dl>

### `clearTransformers()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove all transformers

``` swift
public func clearTransformers() 
```

</dd>
</dl>

### `inputName(for:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Lookup a input name from its unique id

``` swift
public func inputName(for inputUid: MIDIUniqueID) -> String? 
```

#### Parameters

  - forUid: unique id for a input

#### Returns

name of input or nil

</dd>
</dl>

### `uidForInputAtIndex(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Look up the unique id for a input index

``` swift
public func uidForInputAtIndex(_ inputIndex: Int = 0) -> MIDIUniqueID 
```

#### Parameters

  - inputIndex: index of destination

#### Returns

unique identifier for the port

</dd>
</dl>

### `openInput(name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Input port by name

``` swift
public func openInput(name: String = "") 
```

#### Parameters

  - inputIndex: Index of source port

</dd>
</dl>

### `openInput(index:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Input port by index

``` swift
public func openInput(index inputIndex: Int) 
```

#### Parameters

  - inputIndex: Index of source port

</dd>
</dl>

### `openInput(uid:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Input port

``` swift
public func openInput(uid inputUID: MIDIUniqueID) 
```

#### Parameters

  - inputUID: Unique identifier for a MIDI Input

</dd>
</dl>

### `closeInput(name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Input port by name

``` swift
@available(*, deprecated, message: "Try to not use names any more because they are not unique across devices")
    public func closeInput(name: String) 
```

#### Parameters

  - inputIndex: Index of source port

</dd>
</dl>

### `closeInput()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Close input

``` swift
public func closeInput() 
```

</dd>
</dl>

### `closeInput(index:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Input port by index

``` swift
public func closeInput(index inputIndex: Int) 
```

#### Parameters

  - inputIndex: Index of source port

</dd>
</dl>

### `closeInput(uid:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Close a MIDI Input port

``` swift
public func closeInput(uid inputUID: MIDIUniqueID) 
```

#### Parameters

  - inputName: Unique id of the MIDI Input

</dd>
</dl>

### `closeAllInputs()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Close all MIDI Input ports

``` swift
public func closeAllInputs() 
```

</dd>
</dl>

### `destinationName(for:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Lookup a destination name from its unique id

``` swift
public func destinationName(for destUid: MIDIUniqueID) -> String 
```

#### Parameters

  - forUid: unique id for a destination

#### Returns

name of destination or "Unknown"

</dd>
</dl>

### `uidForDestinationAtIndex(_:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Look up the unique id for a destination index

``` swift
public func uidForDestinationAtIndex(_ outputIndex: Int = 0) -> MIDIUniqueID 
```

#### Parameters

  - outputIndex: index of destination

#### Returns

unique identifier for the port

</dd>
</dl>

### `openOutput(name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Output Port by name

``` swift
@available(*, deprecated, message: "Try to not use names any more because they are not unique across devices")
    public func openOutput(name: String) 
```

#### Parameters

  - name: String containing the name of the MIDI Output

</dd>
</dl>

### `openOutput()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Handle the acceptable default case of no parameter without causing a
deprecation warning

``` swift
public func openOutput() 
```

</dd>
</dl>

### `openOutput(index:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Output Port by index

``` swift
public func openOutput(index outputIndex: Int) 
```

#### Parameters

  - outputIndex: Index of destination endpoint

</dd>
</dl>

### `openOutput(uid:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open a MIDI Output Port

``` swift
public func openOutput(uid outputUid: MIDIUniqueID) 
```

#### Parameters

  - outputUid: Unique id of the MIDI Output

</dd>
</dl>

### `closeOutput(name:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Close a MIDI Output port by name

``` swift
public func closeOutput(name: String = "") 
```

#### Parameters

  - name: Name of port to close.

</dd>
</dl>

### `closeOutput(index:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Close a MIDI Output port by index

``` swift
public func closeOutput(index outputIndex: Int) 
```

#### Parameters

  - index: Index of destination port name

</dd>
</dl>

### `closeOutput(uid:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Close a MIDI Output port

``` swift
public func closeOutput(uid outputUid: MIDIUniqueID) 
```

#### Parameters

  - inputName: Unique id of the MIDI Output

</dd>
</dl>

### `sendMessage(_:offset:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send Message with data

``` swift
public func sendMessage(_ data: [MIDIByte],
                            offset: MIDITimeStamp = 0,
                            endpointsUIDs: [MIDIUniqueID]? = nil,
                            virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - data: Array of MIDI Bytes
  - offset: Timestamp offset

</dd>
</dl>

### `clearEndpoints()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Clear MIDI destinations

``` swift
public func clearEndpoints() 
```

</dd>
</dl>

### `sendEvent(_:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send Messsage from MIDI event data

``` swift
public func sendEvent(_ event: MIDIEvent,
                          endpointsUIDs: [MIDIUniqueID]? = nil,
                          virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - event: Event so send

</dd>
</dl>

### `sendNoteOnMessage(noteNumber:velocity:channel:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send a Note On Message

``` swift
public func sendNoteOnMessage(noteNumber: MIDINoteNumber,
                                  velocity: MIDIVelocity,
                                  channel: MIDIChannel = 0,
                                  endpointsUIDs: [MIDIUniqueID]? = nil,
                                  virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel (default: 0)

</dd>
</dl>

### `sendNoteOffMessage(noteNumber:velocity:channel:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send a Note Off Message

``` swift
public func sendNoteOffMessage(noteNumber: MIDINoteNumber,
                                   velocity: MIDIVelocity,
                                   channel: MIDIChannel = 0,
                                   endpointsUIDs: [MIDIUniqueID]? = nil,
                                   virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel (default: 0)

</dd>
</dl>

### `sendControllerMessage(_:value:channel:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send a Continuous Controller message

``` swift
public func sendControllerMessage(_ control: MIDIByte,
                                      value: MIDIByte,
                                      channel: MIDIChannel = 0,
                                      endpointsUIDs: [MIDIUniqueID]? = nil,
                                      virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - control: MIDI Control number
  - value: Value to assign
  - channel: MIDI Channel (default: 0)

</dd>
</dl>

### `sendPitchBendMessage(value:channel:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send a pitch bend message.

``` swift
public func sendPitchBendMessage(value: UInt16,
                                     channel: MIDIChannel = 0,
                                     endpointsUIDs: [MIDIUniqueID]? = nil,
                                     virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - value: Value of pitch shifting between 0 and 16383. Send 8192 for no pitch bending.
  - channel: Channel you want to send pitch bend message. Defaults 0.

</dd>
</dl>

### `sendNoteOnMessageWithTime(noteNumber:velocity:channel:time:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send a message with MIDITimeStamp

``` swift
public func sendNoteOnMessageWithTime(noteNumber: MIDINoteNumber,
                                          velocity: MIDIVelocity,
                                          channel: MIDIChannel = 0,
                                          time: MIDITimeStamp = 0,
                                          endpointsUIDs: [MIDIUniqueID]? = nil,
                                          virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel (default: 0)
  - time: MIDI Timestamp (default: 0)

</dd>
</dl>

### `sendNoteOffMessageWithTime(noteNumber:velocity:channel:time:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send a Note Off Message with timestamp

``` swift
public func sendNoteOffMessageWithTime(noteNumber: MIDINoteNumber,
                                           velocity: MIDIVelocity,
                                           channel: MIDIChannel = 0,
                                           time: MIDITimeStamp = 0,
                                           endpointsUIDs: [MIDIUniqueID]? = nil,
                                           virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel (default: 0)
  - time: MIDI Timestamp (default: 0)

</dd>
</dl>

### `sendMessageWithTime(_:time:endpointsUIDs:virtualOutputPorts:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Send Message with data with timestamp

``` swift
public func sendMessageWithTime(_ data: [MIDIByte],
                                    time: MIDITimeStamp,
                                    endpointsUIDs: [MIDIUniqueID]? = nil,
                                    virtualOutputPorts: [MIDIPortRef]? = nil) 
```

#### Parameters

  - data: Array of MIDI Bytes
  - time: MIDI Timestamp

</dd>
</dl>

### `createVirtualPorts(count:inputPortIDs:outputPortIDs:inputPortNames:outputPortNames:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create set of virtual input and output MIDI ports

``` swift
public func createVirtualPorts(count: Int = 1,
                                   inputPortIDs: [Int32]? = nil,
                                   outputPortIDs: [Int32]? = nil,
                                   inputPortNames: [String]? = nil,
                                   outputPortNames: [String]? = nil) 
```

#### Parameters

  - count: Number of ports to create (default: 1 Virtual Input and 1 Virtual Output)
  - inputPortIDs: Optional list of UIDs for the input port(s) (otherwise they are automatically generated)
  - outputPortIDs: Optional list of UIDs for the output port(s) (otherwise they are automatically generated)
  - inputPortNames: Optional list of names for the input port(s) (otherwise they are automatically generated)
  - outputPortNames: Optional list of names for the output port(s) (otherwise they are automatically generated)

</dd>
</dl>

### `createVirtualInputPorts(count:uniqueIDs:names:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create virtual MIDI input ports (ports sending to AudioKit)

``` swift
public func createVirtualInputPorts(count: Int = 1, uniqueIDs: [Int32]? = nil, names: [String]? = nil) 
```

#### Parameters

  - count: Number of ports to create (default: 1)
  - uniqueIDs: Optional list of IDs (otherwise they are automatically generated)
  - names: Optional list of names (otherwise they are automatically generated)

</dd>
</dl>

### `createVirtualOutputPorts(count:uniqueIDs:names:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create virtual MIDI output ports (ports sending from AudioKit)

``` swift
public func createVirtualOutputPorts(count: Int = 1, uniqueIDs: [Int32]? = nil, names: [String]? = nil) 
```

#### Parameters

  - count: Number of ports to create (default: 1)
  - uniqueIDs: Optional list of IDs (otherwise they are automatically generated)
  - names: Optional list of names (otherwise they are automatically generated)

</dd>
</dl>

### `destroyAllVirtualPorts()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Discard all virtual ports

``` swift
public func destroyAllVirtualPorts() 
```

</dd>
</dl>

### `destroyAllVirtualInputPorts()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Closes the virtual input ports, if created one already.

``` swift
@discardableResult public func destroyAllVirtualInputPorts() -> Bool 
```

#### Returns

Returns true if virtual inputs closed.

</dd>
</dl>

### `destroyAllVirtualOutputPorts()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Closes the virtual output ports, if created one already.

``` swift
@discardableResult public func destroyAllVirtualOutputPorts() -> Bool 
```

#### Returns

Returns true if virtual outputs closed.

</dd>
</dl>
