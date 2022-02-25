#### The configuration file has a tag structure similar to XML:
Assumes that the source:
- Is well-formed, and tags balance
- Does not use "\<tag/\>"-style empty tags
- Does not use attributes
- Is encoded in UTF-8 or ASCII
- Only uses entities &lt; &amp; &gt;
- Only has text in leaf elements

### Struct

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
