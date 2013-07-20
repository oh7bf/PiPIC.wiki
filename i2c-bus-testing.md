### install i2c tools

[Adafruit tutorial](http://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)

### typical wiring RasPi - pic12f675

```textile
3V3 power   ---- Vdd
Ground      ---- Vss
SDA (GPIO0) ---- GP2/INT
SCL (GPIO1) ---- GP3
```

### setting i2c clock rate

File `/etc/modprobe.d/i2c.conf` has a line for example

```
options i2c_bcm2708 baudrate=10000
```
Comment out `blacklist i2c-bcm2708` from file `raspi-blacklist.conf`.
### typical scanning

Scan all the addresses

`i2cdetect -y 1`

This sends 8 bits (7 bit address and R/_W bit) and checks if the SDA is pulled down by the slave on 9th clock cycle for acknowledgement.

Scan range of addresses

`i2cdetect -y 1 0x20 0x26`

### read from address

`i2cdump -y 1 0x26 b`

`i2cget -y 1 0x26`

### write to address (be careful with this)

`i2cset 1 0x26 0xCC 0x55`

First the chip address '0x26' is given. On positive acknowledgement '0xCC' is sent to the chip followed by '0x55'. This usually means that '0xCC' is a register address inside the chip and '0x55' the data to be written into that resgister.