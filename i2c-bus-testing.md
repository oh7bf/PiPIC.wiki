### typical wiring RasPi - pic12f675

```textile
3V3 power   ---- Vdd
Ground      ---- Vss
SDA (GPIO0) ---- GP2/INT
SCL (GPIO1) ---- GP3
```

### typical scanning

To scan all the addresses

`i2cdetect -y 1`

To scan range of addresses

`i2cdetect -y 1 0x20 0x26`

### read from address

`i2cdump -y 1 0x26 b`

`i2cget -y 1 0x26`

### write to address (be careful with this)

`i2cset 1 0x26 0 0x00 b`

