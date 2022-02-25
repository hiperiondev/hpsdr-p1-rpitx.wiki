#### The configuration file has a tag structure similar to XML. 

- #### global
- - debug: true/false
- - iqburst: integer
- - emulation: metis, hermes, griffin, angelia, orion, hermeslite, hermeslite2, orion2, c25

- #### filters
- - enabled: true/false
- - delay: integer
- - type: pin, binary, pcf8575, mcp23016

- #### bands
- - total: bands qty
- - name#n: string
- - lo: freq in kHz
- - hi: freq in kHz
- - lpf: low pass filter id
- - hpf: high pass filter id
