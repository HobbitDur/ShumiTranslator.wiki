These files have a good deal of the Menu text.

3 files are concerned:
* tknmnes1.bin
* tknmnes2.bin
* tknmnes3.bin

Note that those files are actually not use, but instead the one contains in the archive [[mngrp.bin|Mngrp_bin]]

The data consist of a header that contains the __paddings__, corresponding to the offset to string section. Each string section contains a list of offset, followed by the strings.

# Header

| Type   | Size          | Value     | Description                                                                                                               |
|--------|---------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| UInt16 | 2             | Pad_Count | The number of padding. Always **16**.<br/>The real number of padding is the value read + 1 (so 17 in unmodified file).                                                                                    |
| UInt16 | 2 * Pad_count | Paddings  | The padding value leads to the start of string offsets.<br/> **0x0000** must be ignored.  |

# String section

## String Offsets

| Type   | Size               | Value         | Description                                                                   |
|--------|--------------------|---------------|-------------------------------------------------------------------------------|
| UInt16 | 2                  | Offset\_Count | Number of offsets before strings start                                        |
| UInt16 | 2 \* Offset\_count | Offsets       | The offset to the string.<br/> If the offset is **0x0000**, it must be ignored. |

## String

They are in [FF8 string](FF8_string) format 

**\[Start of string location\]** = **\[Start of file\]** + **\[Padding value\]** + **\[String offset value\]**
