# PresetBuilder

Builds presets for Apple sampler to read from

``` swift
public class PresetBuilder 
```

## Methods

### `createAUPreset(dict:path:instrumentName:attack:release:)`

Create an AUPreset from a collection of dictionaries.
dict is a collection of other dictionaries that have the format like this:​

``` swift
public static func createAUPreset(dict: [NSMutableDictionary],
                                      path: String,
                                      instrumentName: String,
                                      attack: Double? = 0,
                                      release: Double? = 0) 
```

  - ***Key:Value***

  - filename: string

  - rootnote: int

  - startnote: int (optional)

  - endnote: int (optional)

#### Parameters

  - dict: Collection of dictionaries with format as given above
  - path: Where the AUPreset will be created
  - instrumentName: The name of the AUPreset
  - attack: Attack duration in seconds
  - release: Release duration in seconds

### `generateDictionary(rootNote:filename:startNote:endNote:)`

This functions returns 1 dictionary entry for a particular sample zone. You then add this to an array,
and feed that into createAUPreset

``` swift
public static func generateDictionary(
        rootNote: Int,
        filename: String,
        startNote: Int,
        endNote: Int) -> NSMutableDictionary 
```

#### Parameters

  - rootNote: Note at which the sample playback is unchanged
  - filename: Name of the file
  - startNote: First note in range
  - endNote: Last note in range

### `buildInstrument(name:connections:envelopes:filter:lfos:zones:filerefs:layers:)`

Build the instrument file

``` swift
public static func buildInstrument(name: String = "Coded Instrument Name",
                                       connections: String = "",
                                       envelopes: String = "",
                                       filter: String = "",
                                       lfos: String = "",
                                       zones: String = "***ZONES***\n",
                                       filerefs: String = "***FILEREFS***\n",
                                       layers: String = "") -> String 
```

#### Parameters

  - name: Coded instrument name
  - connections: Connection XML
  - envelopes: Envelopes XML
  - filter: Filter XML
  - lfos: Low Frequency Oscillator XML
  - zones: Zones XML
  - filerefs: File references XML
  - layers: Combined xml
