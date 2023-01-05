Beduino provides 3 types of 14-segment displays:

![screenshot_20220710_131810](https://user-images.githubusercontent.com/17710938/178142683-fc014663-7ea4-4ec4-85e3-fc353a59bbf4.png)

Each display gets its own techage number, which has to be entered into a I/O module.

Import the file `seg14.c` to be able to use the functions.

### seg14_putchar

Output a character ('A' - 'Z', '0' - '9') to the display

```c
seg14_putchar(port, c);
```

### seg14_putdigit

Output a digit (0 - 9) to the display.

```c
seg14_putdigit(port, val);
```

### seg14_putstr

Output a string ('A' - 'Z', ' ', '0' - '9') to the display.

The number of display blocks must correspond to the string length
and the port numbers must increase from left to right.

```c
seg14_putstr(base_port, s);
```

