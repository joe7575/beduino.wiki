```c
// Erase the EEPROM
func e2p_erase() {
  return system(0x60, 0);
}
```

```c
// Returns the value from the given EEPROM address
func e2p_read_value(address) {
  return system(0x61, address);
}
```

```c
// Write a value to the given EEPROM address
func e2p_write_value(address, value) {
  return system(0x62, address, value);
}
```

```c
// Returns the number of values from the EEPROM starting 
// at the given address.
func e2p_read_block(address, buff, num) {
  return system(0x63, address, buff, num);
}
```

```c
// Write given values to the EEPROM starting 
// at the given address.
func e2p_write_block(address, buff, num) {
  return system(0x64, address, buff, num);
}
```