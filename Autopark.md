### Driver Door
Two packets show the driver door status. 

`0x9B CAN-C byte 3 bit 3 = 1 when driver door closed`

`0x2FA CAN-IHC byte 0 bit 0 = 1 when driver door opened`

0x9B 50 Hz and 0x2FA 2 Hz.

### Driver Seat Belt

`0x1D0 CAN-C byte 2 bit 0 = 1 when driver seat belt buckled`

0x1D0 1 Hz but will increase in frequency when something changes.