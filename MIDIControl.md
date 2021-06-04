# MIDIControl

Common name of MIDI Control number from MIDIByte

``` swift
public enum MIDIControl: MIDIByte 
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
case modulationWheel = 1
```

### `breathControl`

Breath Control (in MIDI Saxophones for example)

``` swift
case breathControl = 2
```

### `footControl`

Foot Control

``` swift
case footControl = 4
```

### `portamento`

Portamento effect

``` swift
case portamento = 5
```

### `dataEntry`

Data Entry

``` swift
case dataEntry = 6
```

### `mainVolume`

Volume (Overall)

``` swift
case mainVolume = 7
```

### `balance`

Balance

``` swift
case balance = 8
```

### `pan`

Stereo Panning

``` swift
case pan = 10
```

### `expression`

Expression Pedal

``` swift
case expression = 11
```

### `damperOnOff`

Damper Pedal, also known as Hold or Sustain

``` swift
case damperOnOff = 64
```

### `portamentoOnOff`

Portamento Toggle

``` swift
case portamentoOnOff = 65
```

### `sustenutoOnOff`

Sustenuto Toggle

``` swift
case sustenutoOnOff = 66
```

### `softPedalOnOff`

Soft Pedal Toggle

``` swift
case softPedalOnOff = 67
```

### `soundVariation`

Sound Variation

``` swift
case soundVariation = 70
```

### `resonance`

Resonance

``` swift
case resonance = 71
```

### `releaseTime`

Release Time

``` swift
case releaseTime = 72
```

### `attackTime`

Attack Time

``` swift
case attackTime = 73
```

### `cutoff`

Cutoff

``` swift
case cutoff = 74
```

### `soundControl6`

Sound Control 6

``` swift
case soundControl6 = 75
```

### `soundControl7`

Sound Control 7

``` swift
case soundControl7 = 76
```

### `soundControl8`

Sound Control 8

``` swift
case soundControl8 = 77
```

### `soundControl9`

Sound Control 9

``` swift
case soundControl9 = 78
```

### `soundControl10`

Sound Control 10

``` swift
case soundControl10 = 79
```

### `gpButton1`

GP Button 1
Decay, or Roland Tone Level 1

``` swift
case gpButton1 = 80
```

### `gpButton2`

Hi Pass Filter Frequency
Roland Tone Level 1
GP Button 2

``` swift
case gpButton2 = 81
```

### `gpButton3`

Roland Tone Level 3
GP Button 3

``` swift
case gpButton3 = 82
```

### `gpButton4`

Roland Tone Level 4
GP Button 4

``` swift
case gpButton4 = 83
```

### `reverbLevel`

Reverb Level

``` swift
case reverbLevel = 91
```

### `tremoloLevel`

Tremolo Level

``` swift
case tremoloLevel = 92
```

### `chorusLevel`

chorus Level

``` swift
case chorusLevel = 93
```

### `celesteLevel`

celeste Level
or Detune

``` swift
case celesteLevel = 94
```

### `phaserLevel`

phaser Level

``` swift
case phaserLevel = 95
```

### `dataEntryPlus`

Data Entry Addition

``` swift
case dataEntryPlus = 96
```

### `dataEntryMinus`

Data Entry Subtraction

``` swift
case dataEntryMinus = 97
```

### `NrpnLsb`

Non Registered Parameter Number LSB

``` swift
case NrpnLsb = 98
```

### `NrpnMsb`

Non Registered Parameter Number MSB

``` swift
case NrpnMsb = 99
```

### `RpnLsb`

Registered Parameter Number LSB

``` swift
case RpnLsb = 100
```

### `RpnMsb`

Registered Parameter Number MSB

``` swift
case RpnMsb = 101
```

### `allSoundsOff`

All sounds off

``` swift
case allSoundsOff = 120
```

### `allControllersOff`

All controllers off

``` swift
case allControllersOff = 121
```

### `localControlOnOff`

Enable local control

``` swift
case localControlOnOff = 122
```

### `allNotesOff`

MIDI Panic

``` swift
case allNotesOff = 123
```

### `omniModeOff`

Omni Mode Off

``` swift
case omniModeOff = 124
```

### `omniModeOn`

Omni Mode On

``` swift
case omniModeOn = 125
```

### `monoOperation`

Mono Operation

``` swift
case monoOperation = 126
```

### `polyOperation`

Poly Operation

``` swift
case polyOperation = 127
```

### `cc0`

Bank Select Most Significant Byte
Continuous Controller Number 0

``` swift
case cc0 = 0
```

### `cc3`

Continuous Controller Number 3

``` swift
case cc3 = 3
```

### `cc9`

Continuous Controller Number 9

``` swift
case cc9 = 9
```

### `cc12`

Effect Control 1
Continuous Controller Number 12

``` swift
case cc12 = 12
```

### `cc13`

Effect Control 2
Continuous Controller Number 13

``` swift
case cc13 = 13
```

### `cc14`

Continuous Controller Number 14

``` swift
case cc14 = 14
```

### `cc15`

Continuous Controller Number 15

``` swift
case cc15 = 15
```

### `cc16`

Continuous Controller Number 16

``` swift
case cc16 = 16
```

### `cc17`

Continuous Controller Number 17

``` swift
case cc17 = 17
```

### `cc18`

Continuous Controller Number 18

``` swift
case cc18 = 18
```

### `cc19`

Continuous Controller Number 19

``` swift
case cc19 = 19
```

### `cc20`

Continuous Controller Number 20

``` swift
case cc20 = 20
```

### `cc21`

Continuous Controller Number 21

``` swift
case cc21 = 21
```

### `cc22`

Continuous Controller Number 22

``` swift
case cc22 = 22
```

### `cc23`

Continuous Controller Number 23

``` swift
case cc23 = 23
```

### `cc24`

Continuous Controller Number 24

``` swift
case cc24 = 24
```

### `cc25`

Continuous Controller Number 25

``` swift
case cc25 = 25
```

### `cc26`

Continuous Controller Number 26

``` swift
case cc26 = 26
```

### `cc27`

Continuous Controller Number 27

``` swift
case cc27 = 27
```

### `cc28`

Continuous Controller Number 28

``` swift
case cc28 = 28
```

### `cc29`

Continuous Controller Number 29

``` swift
case cc29 = 29
```

### `cc30`

Continuous Controller Number 30

``` swift
case cc30 = 30
```

### `cc31`

Continuous Controller Number 31

``` swift
case cc31 = 31
```

### `cc32`

Bank Select Least Significant Byte
MSB is CC 0
Continuous Controller Number 31

``` swift
case cc32 = 32
```

### `modulationWheelLsb`

Modulation Wheel Least Significant Byte
MSB is CC 1
Continuous Controller Number 33

``` swift
case modulationWheelLsb = 33
```

### `breathControllerLsb`

Breath Controller Least Significant Byte
MSB is CC 2
Continuous Controller Number 34

``` swift
case breathControllerLsb = 34
```

### `footControlLsb`

MSB is CC 3
?? 35 ??
Foot Control Least Significant Byte
MSB is CC 4
Continuous Controller Number 35

``` swift
case footControlLsb = 35
```

### `portamentoLsb`

Portamento Time Least Significant Byte
MSB is CC 5
Continuous Controller Number 37

``` swift
case portamentoLsb = 37
```

### `dataEntryLsb`

Data Entry Least Significant Byte
MSB is CC 6
Continuous Controller Number 38

``` swift
case dataEntryLsb = 38
```

### `mainVolumeLsb`

Main Volume Least Significant Byte
MSB is CC 7
Continuous Controller Number 39

``` swift
case mainVolumeLsb = 39
```

### `balanceLsb`

Balance Least Significant Byte
MSB is CC 8
Continuous Controller Number 40

``` swift
case balanceLsb = 40
```

### `panLsb`

Pan Position Least Significant Byte
MSB is CC 10
Continuous Controller Number 42

``` swift
case panLsb = 42
```

### `expressionLsb`

Expression Least Significant Byte
MSB is CC 11
Continuous Controller Number 43

``` swift
case expressionLsb = 43
```

### `effectControl1Lsb`

Effect Control 1 Least Significant Byte
MSB is CC 12
Roland Protamento on and rate
Continuous Controller Number 44

``` swift
case effectControl1Lsb = 44
```

### `effectControl2Lsb`

Effect Control 2 Least Significant Byte
MSB is CC 13
Continuous Controller Number 45

``` swift
case effectControl2Lsb = 45
```

## Properties

### `description`

Printable String

``` swift
public var description: String 
```
