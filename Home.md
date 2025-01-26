# Presentation
ShumiTranslator allows to modify the following files in the game:
* kernel.bin
* namedic.bin
* mngrp.bin (and mngrphd.bin)
* FF8.exe
* c0mxxx.dat
* field.fs

This tool only modifies the FF8 text. It modifies some "data" as every string is linked to an offset that indicate the position, but it doesn't intend to modify the value that some files hold (for example the damage value in kernel.bin)

Each file has specific rules on how the file is architecture. There is also some common ground.
This wiki aims to give all info about the FF8 Text in all files. For this it will be separated between the following sections:

* Common logic
  * [[FF8 character|FF8_char]]
  * [[FF8 string|FF8_string]]

* [[m00x.bin and m00x.msg|m00x]]
* [[Namedic.bin|Namedic_bin]]
* [Kernel.bin](https://github.com/DarkShinryu/doomtrain/wiki)
* [[Mngrp.bin|Mngrp_bin]]
  * [[Mngrphd.bin|Mngrphd_bin]]
  * [[tkmnmes.bin|tkmnmes_bin]]
  * [[mngrp string|Mngrp_string_section]]
  * [[mngrp TextBox|Mngrp_TextBox_section]]


