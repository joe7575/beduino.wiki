Import the file `eeprom.c` to be able to use the functions.

### e2p_erase

Erase the EEPROM.

```c
e2p_erase();
```

### e2p_read_value

Returns the value from the given EEPROM address.

```c
value = e2p_read_value(address);
```

### e2p_write_value

Write a value to the given EEPROM address.

```c
e2p_write_value(address, value);
```

### e2p_read_block

Returns the number of values from the EEPROM starting at the given address.

```c
e2p_read_block(address, buffer, number);
```

- *buffer* is for the result
- *number* is the number of words to be read (<= size of the array *buffer*)

**Example:**

```c
const SIZE = 10;
static var buff[SIZE];

e2p_read_block(0x100, buff, SIZE);
```


### e2p_write_block

Write given values to the EEPROM starting at the given address.

```c
e2p_write_block(address, buffer, number);
```

- *buffer* is the array with the values to be written
- *number* is the number of words to be written

**Example:**

```c
static var buff[] = {1, 2, 3, 4, 5};

e2p_write_block(0x100, buff, 5);
```
