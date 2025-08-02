# Campaign

## Table of Contents
- [Campaign](#campaign)
  - [Properties](#campaign-properties)
    - [Length](#campaign-properties-length)
- [Campaign Information](#campaign-information)
  - [Fields](#campaign-information-fields)
    - [header](#campaign-information-fields-header)
    - [name](#campaign-information-fields-name)
- [Level Data](#level-data)
  - [Fields](#level-data-fields)
    - [brodownLevel](#level-data-fields-brodownlevel)
    - [levels](#level-data-fields-levels)
- [Serialization](#serialization)
  - [Methods](#serialization-methods)
    - [Deserialize](#serialization-methods-deserialize)
    - [Serialize](#serialization-methods-serialize)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [ToString](#helper--utility-methods-tostring)

<a id="campaign"></a>
## Campaign

<a id="campaign-properties"></a>
### Properties

<a id="campaign-properties-length"></a>
#### `public int Length { get; set; }`

Gets the number of levels in the campaign by returning the length of the levels
 array.

---

<a id="campaign-information"></a>
## Campaign Information

<a id="campaign-information-fields"></a>
### Fields

<a id="campaign-information-fields-header"></a>
#### `public CampaignHeader header = new CampaignHeader()`

Contains additional campaign metadata. Marked with [XmlIgnore] attribute, indicating
 it's not included in XML serialization. The header.name is preferred over the name
 field for display purposes when available.

---

<a id="campaign-information-fields-name"></a>
#### `public string name`

The name of the campaign. This field is used during serialization/deserialization to
 persist the campaign name, and as a fallback display name in ToString() when the
 header.name is not available.

---

<a id="level-data"></a>
## Level Data

<a id="level-data-fields"></a>
### Fields

<a id="level-data-fields-brodownlevel"></a>
#### `public int brodownLevel = -1`

Specifies which level index to use for Brodown game mode within this campaign. A
 value of -1 indicates the default Brodown level should be used. When set to a valid
 level index (0 to Length-1), that specific level will be loaded when entering
 Brodown mode.

---

<a id="level-data-fields-levels"></a>
#### `public MapData[] levels = new MapData[0]`

Array containing all the level data (MapData objects) that make up this campaign.
 Each MapData represents a single level with its terrain, enemies, and objectives.
 Initialized to an empty array by default.

---

<a id="serialization"></a>
## Serialization

<a id="serialization-methods"></a>
### Methods

<a id="serialization-methods-deserialize"></a>
#### `public void Deserialize(BinaryReader br)`

Deserializes campaign data from a binary stream when loading. Reads the campaign
 name (handling null values), brodownLevel index, level count, then creates and
 deserializes each level's MapData.

**Parameters:**
- **BinaryReader br**: The BinaryReader to read the serialized data from

---

<a id="serialization-methods-serialize"></a>
#### `public void Serialize(BinaryWriter bw)`

Serializes the campaign data to a binary stream for saving. Writes the campaign name
 (handling null values), brodownLevel index, level count, and then serializes each
 level's MapData.

**Parameters:**
- **BinaryWriter bw**: The BinaryWriter to write the serialized data to

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-tostring"></a>
#### `public override string ToString()`

Returns a string representation of the campaign. If a header exists, uses
 header.name; otherwise uses the name field. Includes the total number of levels in
 the format "Campaign: [name]. levels: [count]".

**Returns:**
- `string`: A formatted string describing the campaign name and level count

---
