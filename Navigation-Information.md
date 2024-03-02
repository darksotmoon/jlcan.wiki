## 0x35C Navi flags

0x35C CAN-IHS bus contains the distance to next navigation waypoint plus flags

### Distance

`xx xx ?? ?? ?? ??` 

distance in feet x 10

### Flags

`?? ?? xx ?? ?? ??` 

## 0x376 Navi flags 2

0x376 contains more navi flags

`?? ?? ?x ?? ?? ??` 

4 = normal, 6 = ?, 2 = ?

## 0x3BC Navi data

0x3BC contains the street name, time, distance for navigation.  Format is similar to the media information 0x328.

### Information type

`?? ?X ?? ?? ?? ?? ?? ??`

* 1 = street name
* 2 = ?
* 4 = ?
* 7 = time
* 8 = distance
