# Presentation
ShumiTranslator allows to modify lots of files in the game:
* kernel.bin
* namedic.bin
* mngrp.bin

This tool only modifies the FF8 text. It modifies some "data" as every string is linked to an offset that indicate the position, but it doesn't intend to modify the value that some files hold (for example the damage value in kernel.bin)

Each file has specific rules on how the file is architecture. There is also some common ground.
This wiki aims to give all info about the FF8 Text in all files. For this it will be separated between the following sections:

* Common logic
  * FF8 character
  * FF8Text
* tkmnmesx.bin
  * File architecture
* m00x.bin and m00x.msg
* Kernel.bin
* Mngrp.bin
  * File architecture
  * mngrp string
  * mngrp TextBox string

