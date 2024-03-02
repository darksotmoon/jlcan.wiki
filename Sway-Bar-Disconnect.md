This is a test where the sway bar was disconnected, then once the vehicle speed exceeded 18mph the sway bar re-connected automatically.

Pressing the sway bar button shows up on bit 10 of 0x26F

![1709348909108](https://github.com/darksotmoon/jlcan/assets/160681190/01ef6e43-e1f7-4505-93f3-ef5e1f159784)

Packet 0x371 shows the sway bar status

`0x371 01 00 00 00 00 00 00 00 = connected`<br>
`0x371 80 02 00 00 00 00 00 00`<br>
`0x371 50 02 00 00 00 00 00 00`<br>
`0x371 70 01 00 00 00 00 00 00 = disconnected`<br>
...<br>
`0x371 70 01 00 00 00 00 00 00 = disconnected`<br>
`0x371 31 02 00 00 00 00 00 00`<br>
`0x371 41 02 00 00 00 00 00 00`<br>
`0x371 61 00 00 00 00 00 00 00`<br>
`0x371 01 00 00 00 00 00 00 00 = connected`<br>

Disconnecting or reconnecting in progress<br>
![1709348994905](https://github.com/darksotmoon/jlcan/assets/160681190/19fa6c78-4f28-49a3-93fd-56d747492a0d)<br>
Disconnected flag<br>
![1709349051239](https://github.com/darksotmoon/jlcan/assets/160681190/08385aa3-e7fc-4b41-b00f-988db88564ad)<br>
Connected flag<br>
![1709349176474](https://github.com/darksotmoon/jlcan/assets/160681190/4e5ee188-4c3f-4602-8e64-d08a7e9d7b37)<br>
Something I believe is plunger position<br>
![1709349212961](https://github.com/darksotmoon/jlcan/assets/160681190/51ae2969-4a2e-41f5-909e-f7b8e30a984d)<br>
