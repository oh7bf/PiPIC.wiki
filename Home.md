[[pipicdataflow.png]]

PiPIC dataflow diagram. The i2c service writes data to 5 byte receiver buffer and send data from 4 byte transmit buffer. The received bytes are interpreted in the command loop. This loop can copy values from time register, event status, I/O files or arbitrary file register location. The commands can also set bits in GPIO, write byte to GPIO/TRISIO registers, and set event and time triggered commands. The timed task is executed when the count down goes to zero. If the event triggered tasks are enabled, the corresponding command is executed in the event loop. TODO: initialization from configuration file in EEPROM. All this is done on a relative inexpensive silicon pic12f675 with 64 bytes of data memory and 1 kword of program memory.


