Packet 0x328 media information (both CAN-C and CAN-IHS)

Shows media information on the cluster when the cluster media page is selected.

Broadcast complete information every 1.5 seconds.

Multi-line packets.

### Line number

`X? ?? ?? ?? ?? ?? ?? ??`

Descends to the final line number of 0

### Information type

`?? ?X ?? ?? ?? ?? ?? ??`

* 1 = station / media 
* 2 = genre / artist
* 3 = song

### New line flag

`?? X? ?? ?? ?? ?? ?? ??`

4 = new line

### UTF8 data

`?? ?? XX XX XX XX XX XX`

A maximum of three characters per CAN packet can be sent.

### Example

`0x328 00 41 00 55 00 53 00 42` = line 0, new line, media, data = 'USB'

`0x328 30 42 00 44 00 69 00 72` = line 3, new line, artist, data = 'Dir'<br>
`0x328 20 02 00 65 00 20 00 53` = line 2, artist, data = 'e s'<br>
`0x328 10 02 00 74 00 72 00 61` = line 1, artist, data = 'tra'<br>
`0x328 00 02 00 69 00 74 00 73` = line 0, artist, data = 'its'<br>