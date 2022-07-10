![stopuhr](https://user-images.githubusercontent.com/17710938/178140471-2018fc32-cafb-4006-b6b7-ff7073541099.png)

Example of a stop watch with displays for the last 5 results and the top 5 results.

It has a start and a stop button. The start button can be placed far away (The controller's map block does not need to be loaded for the clock to start, the timings are stored in the TA4 buttons).

> **Note:**
Both buttons must be configured with the open-end wrench (Techage Info Tool) so that they only send a "1" and no on/off sequence.

The program is divided into 4 files:

#### `sw_init.c` with configuration parameters

```c
// Standard libs
import "seg14.c"
import "ta_iom.c"
import "stdlib.asm"
import "string.asm"
import "eeprom.c"
import "ta_iom.c"
import "os.c"

// Configuration
const STRT = 0;   // button
const STOP = 1;   // button
const LCD1 = 2;   // last 5
const LCD2 = 3;   // top 5
const SEG1 = 8;   // tenth
const SEG2 = 9;   // seconds
const SEG3 = 10;  // seconds
const SEG4 = 11;  // minutes
const SEG5 = 12;  // minutes

const MIN_DT = 600;  // Minimum time: 1 min
const MAX_DT = 1800; // Maximum time: 3 min
```

The ports do not need to be adjusted if the I/O modules are configured as shown in the picture. Only the min/max timings have to be adjusted to your needs.

