# Presentation
ShumiTranslator allows to modify the following files in the game:
* kernel.bin
* namedic.bin
* mngrp.bin

This tool only modifies the FF8 text. It modifies some "data" as every string is linked to an offset that indicate the position, but it doesn't intend to modify the value that some files hold (for example the damage value in kernel.bin)

Each file has specific rules on how the file is architecture. There is also some common ground.
This wiki aims to give all info about the FF8 Text in all files. For this it will be separated between the following sections:

* Common logic
  * [FF8 character](FF8_char.md)
  * [FF8 string](FF8_string.md)
* [tkmnmes.bin](tkmnmes_bin.md)
* m00x.bin and m00x.msg
* [Namedic.bin](Namedic_bin.md)
* [Kernel.bin](https://github.com/DarkShinryu/doomtrain/wiki)
* [Mngrp.bin](Mngrp_bin.md)
  * [mngrp string](Mngrp_string_section.md)
  * [mngrp TextBox](Mngrp_TextBox_section.md)

