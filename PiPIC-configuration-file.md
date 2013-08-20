Probably the best reference of the different registers is in the data sheet of 
[PIC12F675](http://ww1.microchip.com/downloads/en/devicedoc/41190g.pdf).
The initial values that are written to these registers are stored in the EEPROM. This allows using the four pins GP0, GP1, GP4 and GP5 on PiPIC for different purposes, like digital input/output, analog voltage input, comparator input or counter with optionally gating input line. The EEPROM address should be checked from the
_pic12si2c.asm_. At the time of writing the addresses were as follows.

```textile
ini_CMCON       equ     H'10'   ; default H'00'
ini_GPIO        equ     H'11'   ; default H'00'
ini_ADCON0      equ     H'12'   ; default H'00'
ini_ANSEL       equ     H'13'   ; default H'00'
ini_VRCON       equ     H'14'   ; default H'00'
ini_TRISIO      equ     H'15'   ; default H'FF'
ini_T1CON       equ     H'16'   ; default H'00'
ini_IOC         equ     H'17'   ; default H'00'
```

These are stored as bits inverted to the EEPROM except for the TRISIO initialization.

The i2c chip address is stored to

```
i2caddr         equ     H'20'   ; 0xFF use 0x26 instead
```

If the most significant bit is one on this EEPROM location the default i2c address 0x26 is used instead.
