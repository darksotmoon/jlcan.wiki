## 0x35C Navi flags

0x35C CAN-IHS bus contains the distance to next navigation waypoint plus flags

### Distance

`xx xx ?? ?? ?? ??` 

distance in feet x 10

### Flags

`?? ?? xx ?? ?? ??` 

This packet is not necessary for navigational display on the cluster.

## 0x376 Navi flags

0x376 contains more navi flags

`FF FF ?a bb bb ?c d? 00` 

a = display flag : 4 = normal, 6 = ?, 2 = show turn by turn information

b = distance, units depend on flag below

c = arrow type : 1 = left, 2 = right, 3 = slight left, 4 = slight right, 5 = sharp left, 6 = sharp right, 7 = fork left, 8 = fork right, 9 = straight, A = u turn left

d = distance unit : 0 = no distance, 1 = miles, 2 = feet, 3 = km, 4 = meters, 5 = yards

## 0x3BC Navi data

0x3BC contains the street name, time, distance for navigation.  Format is similar to the media information 0x328.

### Information type

`?? ?X ?? ?? ?? ?? ?? ??`

* 1 = street name
* 2 = ?
* 4 = ?
* 7 = time
* 8 = distance

Only street name seems to be displayed. 
