[[PiPICinterfaceb.jpg]]

The PIC programmer described in [rpp](http://holdenc.altervista.org/rpp/)
and [rpp-tlc](http://www.volny.cz/tlc/rpp/). Own printed circuit board was done with toner transfer method. 
The same board can supply also +5 V for the PIC testing circuits without Raspi.

The following device tree overlay can be used to set GPIO8 floating without
pull-up or pull-down (thanks to fivdi). This is needed for the hardware 
interface to work correctly when reading data from the PIC.

```textile
/dts-v1/;
/plugin/;

/ {
    compatible = "brcm,bcm2708";

    fragment@0 {
        target = <&gpio>;
        __overlay__ {
            pinctrl-names = "default";
            pinctrl-0 = <&my_pins>;

            my_pins: my_pins {
                brcm,pins = <8>;     /* gpio no. */
                brcm,function = <0>; /* 0:in, 1:out */
                brcm,pull = <0>;     /* 2:up 1:down 0:none */
            };
        };
    };
};
```

The compiled file could be for example 
_/boot/overlays/rpp-overlay.dtb_ and to the _/boot/config.txt_ you could
add a line

```textile
dtoverlay=rpp
```

after compiling the device tree file _rpp-overlay.dts_ with dtc(1).

