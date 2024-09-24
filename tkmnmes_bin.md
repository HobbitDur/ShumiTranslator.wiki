---
title: Tkmnmes.bin
---

These files have a good deal of the Menu text.

3 files are concerned:
* tknmnes1.bin
* tknmnes2.bin
* tknmnes3.bin

The data consist of a header that contains the __paddings__, corresponding to a number of string section. Each string section contains a list of offset, followed by the strings.

# Header

| Type   | Size          | Value     | Description                                                                                                                      |
|--------|---------------|-----------|----------------------------------------------------------------------------------------------------------------------------------|
| UInt16 | 2             | Pad_Count | The number of padding. Always **16**                                                                                             |
| UInt16 | 2 * Pad_count | Paddings  | The padding value leads to the start of string offsets.<br/> Can be **0x00** (ignore those). <br/> First one is usually **0x36** |

# String section

## String Offsets

| Type   | Size               | Value         | Description                                                               |
|--------|--------------------|---------------|---------------------------------------------------------------------------|
| UInt16 | 2                  | Offset\_Count | Number of offsets before strings start                                    |
| UInt16 | 2 \* Offset\_count | Offsets       | The offset value points to start of a string Can be **0x00** ignore those |

## String

They are in [FF8Text](FF8_format.md).   format 
**\[Start of string location\]** = **\[Start of file\]** + **\[Padding value\]** + **\[String offset value\]**
