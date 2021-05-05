# MultiChannelInputNodeTapDelegate

Delegate for the Mutli-Channel Input Node Tap

``` swift
public protocol MultiChannelInputNodeTapDelegate: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### tapInstalled(sender:​)

Sent when the tap is installed on the inputNode

``` swift
func tapInstalled(sender: MultiChannelInputNodeTap)
```

### tapRemoved(sender:​)

Sent when the tap is removed on the inputNode

``` swift
func tapRemoved(sender: MultiChannelInputNodeTap)
```

### dataProcessed(sender:​frameLength:​time:​)

Receive updates as data is captured. Useful event for updating VU meters or waveforms.
In cases where a DAW has a record enabled track that wants to show input levels
outside of tracking recording, this is how.

``` swift
func dataProcessed(sender: MultiChannelInputNodeTap,
                       frameLength: AVAudioFrameCount,
                       time: AVAudioTime)
```
