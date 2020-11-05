Welcome to the Go_Kart wiki!

<in the pi>
- enable Bluetooth connection from pi to Bluetooth module HC-05/06
- [link](https://www.raspberrypi.org/forums/viewtopic.php?t=247293#p1510439)
[link]([link](https://www.raspberrypi.org/forums/viewtopic.php?t=247293#p1510439))

```bash
sudo rfcomm bind <filename> <mac address of bluetooth module> 
// note file name can be example: 0, name. resulting to /dev/rfcomm0, /dev/name
sudo rfcomm release <filename>
```