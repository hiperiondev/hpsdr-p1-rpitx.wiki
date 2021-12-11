WARNING! start as root!

# hpsdr-p1-rpitx [flags]
or (better)
# nice -n 0 hpsdr-p1-rpitx [flags]

example:
# nice -n 0 /home/pi/hpsdr-p1-rpitx -debug -iqburst 100

```
flags:
-atlas:       ATLAS emulation. ATLAS bus with Mercury/Penelope boards
-hermes:      HERMES emulation. ANAN10, ANAN100
-griffin:     GRIFFIN emulation.
-angelia:     ANGELIA emulation. ANAN100D
-orion:       ORION emulation. ANAN200D
-orion2:      ORION2 emulation. ANAN7000, ANAN8000
-hermeslite:  HERMES LITE emulation.
-hermeslite2: HERMES LITE 2 emulation.
-c25:         C25 emulation. RedPitaya based boards with fixed ADC connections
-debug:       Show console messages.
-iqburst:     Set buffer width for librpitx burst (default 100).
```