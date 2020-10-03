# MIDIControl

Common name of MIDI Control number from MIDIByte

``` swift
public enum MIDIControl
```

  - ModulationWheel: Modulation Control

  - BreathControl: Breath Control (in MIDI Saxophones for example)

  - FootControl: Foot Control

  - Portamento: Portamento effect

  - DataEntry: Data Entry

  - MainVolume: Volume (Overall)

  - Balance

  - Pan: Stereo Panning

  - Expression: Expression Pedal

  - LSB: Least Significant Byte

  - DamperOnOff: Damper Pedal, also known as Hold or Sustain

  - PortamentoOnOff: Portamento Toggle

  - SustenutoOnOff: Sustenuto Toggle

  - SoftPedalOnOff: Soft Pedal Toggle

  - DataEntryPlus: Data Entry Addition

  - DataEntryMinus: Data Entry Subtraction

  - LocalControlOnOff: Enable local control

  - AllNotesOff: MIDI Panic

  - CC\# (0, 3, 9, 12-31) Unnamed Continuous Controllers

## Inheritance

`MIDIByte`

## Enumeration Cases

### `modulationWheel`

Modulation Control

``` swift
case modulationWheel
```

### `breathControl`

Breath Control (in MIDI Saxophones for example)

``` swift
case breathControl
```

### `footControl`

Foot Control

``` swift
case footControl
```

### `portamento`

Portamento effect

``` swift
case portamento
```

### `dataEntry`

Data Entry

``` swift
case dataEntry
```

### `mainVolume`

Volume (Overall)

``` swift
case mainVolume
```

### `balance`

Balance

``` swift
case balance
```

### `pan`

Stereo Panning

``` swift
case pan
```

### `expression`

Expression Pedal

``` swift
case expression
```

### `damperOnOff`

Damper Pedal, also known as Hold or Sustain

``` swift
case damperOnOff
```

### `portamentoOnOff`

Portamento Toggle

``` swift
case portamentoOnOff
```

### `sustenutoOnOff`

Sustenuto Toggle

``` swift
case sustenutoOnOff
```

### `softPedalOnOff`

Soft Pedal Toggle

``` swift
case softPedalOnOff
```

### `soundVariation`

Sound Variation

``` swift
case soundVariation
```

### `resonance`

Resonance

``` swift
case resonance
```

### `releaseTime`

Release Time

``` swift
case releaseTime
```

### `attackTime`

Attack Time

``` swift
case attackTime
```

### `cutoff`

Cutoff

``` swift
case cutoff
```

### `soundControl6`

Sound Control 6

``` swift
case soundControl6
```

### `soundControl7`

Sound Control 7

``` swift
case soundControl7
```

### `soundControl8`

Sound Control 8

``` swift
case soundControl8
```

### `soundControl9`

Sound Control 9

``` swift
case soundControl9
```

### `soundControl10`

Sound Control 10

``` swift
case soundControl10
```

### `gpButton1`

GP Button 1
Decay, or Roland Tone Level 1

``` swift
case gpButton1
```

### `gpButton2`

Hi Pass Filter Frequency
Roland Tone Level 1
GP Button 2

``` swift
case gpButton2
```

### `gpButton3`

Roland Tone Level 3
GP Button 3

``` swift
case gpButton3
```

### `gpButton4`

Roland Tone Level 4
GP Button 4

``` swift
case gpButton4
```

### `reverbLevel`

Reverb Level

``` swift
case reverbLevel
```

### `tremoloLevel`

Tremolo Level

``` swift
case tremoloLevel
```

### `chorusLevel`

chorus Level

``` swift
case chorusLevel
```

### `celesteLevel`

celeste Level
or Detune

``` swift
case celesteLevel
```

### `phaserLevel`

phaser Level

``` swift
case phaserLevel
```

### `dataEntryPlus`

Data Entry Addition

``` swift
case dataEntryPlus
```

### `dataEntryMinus`

Data Entry Subtraction

``` swift
case dataEntryMinus
```

### `NrpnLsb`

Non Registered Parameter Number LSB

``` swift
case NrpnLsb
```

### `NrpnMsb`

Non Registered Parameter Number MSB

``` swift
case NrpnMsb
```

### `RpnLsb`

Registered Parameter Number LSB

``` swift
case RpnLsb
```

### `RpnMsb`

Registered Parameter Number MSB

``` swift
case RpnMsb
```

### `allSoundsOff`

All sounds off

``` swift
case allSoundsOff
```

### `allControllersOff`

All controllers off

``` swift
case allControllersOff
```

### `localControlOnOff`

Enable local control

``` swift
case localControlOnOff
```

### `allNotesOff`

MIDI Panic

``` swift
case allNotesOff
```

### `omniModeOff`

Omni Mode Off

``` swift
case omniModeOff
```

### `omniModeOn`

Omni Mode On

``` swift
case omniModeOn
```

### `monoOperation`

Mono Operation

``` swift
case monoOperation
```

### `polyOperation`

Poly Operation

``` swift
case polyOperation
```

### `cc0`

Bank Select Most Significant Byte
Continuous Controller Number 0

``` swift
case cc0
```

### `cc3`

Continuous Controller Number 3

``` swift
case cc3
```

### `cc9`

Continuous Controller Number 9

``` swift
case cc9
```

### `cc12`

Effect Control 1
Continuous Controller Number 12

``` swift
case cc12
```

### `cc13`

Effect Control 2
Continuous Controller Number 13

``` swift
case cc13
```

### `cc14`

Continuous Controller Number 14

``` swift
case cc14
```

### `cc15`

Continuous Controller Number 15

``` swift
case cc15
```

### `cc16`

Continuous Controller Number 16

``` swift
case cc16
```

### `cc17`

Continuous Controller Number 17

``` swift
case cc17
```

### `cc18`

Continuous Controller Number 18

``` swift
case cc18
```

### `cc19`

Continuous Controller Number 19

``` swift
case cc19
```

### `cc20`

Continuous Controller Number 20

``` swift
case cc20
```

### `cc21`

Continuous Controller Number 21

``` swift
case cc21
```

### `cc22`

Continuous Controller Number 22

``` swift
case cc22
```

### `cc23`

Continuous Controller Number 23

``` swift
case cc23
```

### `cc24`

Continuous Controller Number 24

``` swift
case cc24
```

### `cc25`

Continuous Controller Number 25

``` swift
case cc25
```

### `cc26`

Continuous Controller Number 26

``` swift
case cc26
```

### `cc27`

Continuous Controller Number 27

``` swift
case cc27
```

### `cc28`

Continuous Controller Number 28

``` swift
case cc28
```

### `cc29`

Continuous Controller Number 29

``` swift
case cc29
```

### `cc30`

Continuous Controller Number 30

``` swift
case cc30
```

### `cc31`

Continuous Controller Number 31

``` swift
case cc31
```

### `cc32`

Bank Select Least Significant Byte
MSB is CC 0
Continuous Controller Number 31

``` swift
case cc32
```

### `modulationWheelLsb`

Modulation Wheel Least Significant Byte
MSB is CC 1
Continuous Controller Number 33

``` swift
case modulationWheelLsb
```

### `breathControllerLsb`

Breath Controller Least Significant Byte
MSB is CC 2
Continuous Controller Number 34

``` swift
case breathControllerLsb
```

### `footControlLsb`

MSB is CC 3
?? 35 ??
Foot Control Least Significant Byte
MSB is CC 4
Continuous Controller Number 35

``` swift
case footControlLsb
```

### `portamentoLsb`

Portamento Time Least Significant Byte
MSB is CC 5
Continuous Controller Number 37

``` swift
case portamentoLsb
```

### `dataEntryLsb`

Data Entry Least Significant Byte
MSB is CC 6
Continuous Controller Number 38

``` swift
case dataEntryLsb
```

### `mainVolumeLsb`

Main Volume Least Significant Byte
MSB is CC 7
Continuous Controller Number 39

``` swift
case mainVolumeLsb
```

### `balanceLsb`

Balance Least Significant Byte
MSB is CC 8
Continuous Controller Number 40

``` swift
case balanceLsb
```

### `panLsb`

Pan Position Least Significant Byte
MSB is CC 10
Continuous Controller Number 42

``` swift
case panLsb
```

### `expressionLsb`

Expression Least Significant Byte
MSB is CC 11
Continuous Controller Number 43

``` swift
case expressionLsb
```

### `effectControl1Lsb`

Effect Control 1 Least Significant Byte
MSB is CC 12
Roland Protamento on and rate
Continuous Controller Number 44

``` swift
case effectControl1Lsb
```

### `effectControl2Lsb`

Effect Control 2 Least Significant Byte
MSB is CC 13
Continuous Controller Number 45

``` swift
case effectControl2Lsb
```
