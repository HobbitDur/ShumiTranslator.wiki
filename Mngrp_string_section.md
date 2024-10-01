# Header String Offsets

| Type                    | Size               | Value         | Description                                                                   |
|-------------------------|--------------------|---------------|-------------------------------------------------------------------------------|
| UInt16                  | 2                  | Offset\_Count | Number of offsets before strings start                                        |
| UInt16\[Offset\_Count\] | 2 \* Offset\_count | Offsets       | The offset value points to start of a string. <br/> **0x0000** must be ignored. |

# String

They are in [FF8 string](FF8_string) format 

**\[Start of string location\]** = **\[Start of section\]** + **\[String offset value\]**
