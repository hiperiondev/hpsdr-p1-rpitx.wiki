```
  The system is very sensitive to process load.
  One way to calibrate for the least amount of unwanted noise is by modifying the
IQBURST parameter.
  A value of 1000 is conservative and works relatively well, but can cause problems
in some implementations.
  Too low a value will cause excessive transmission cuts while too large a value will
cause excessive startup and termination delays.
  A simple way to test it is to connect the linhpsdr and send a tone without
modulation (Tune) and modify the parameter until no noise is generated. 
```