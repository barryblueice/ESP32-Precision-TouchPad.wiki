## **2.4G Reciever's MAC Address Setting:**

You need to config MAC address of 2.4G reciever for PTP device firmware.

Modified `Receiver MAC Address` value in `sdkconfig`->`TouchPad Wireless Configuration`，default format is `FF:FF:FF:FF:FF:FF`。

<img width="541" height="91" alt="image" src="https://github.com/user-attachments/assets/11caf845-0e88-4c89-b9e6-1fe0ae60800f" />

Re-burning firmware by `idf.py fullclean && idf.py build && idf.py.flash` after configuration.

***

## **Wireless Mode Auto Pair：**

TouchPad will change to 2.4G wireless mode automatically after USB cable is disconnected.

Insert the reciever, red LED is on, device is powered：

![437d949b1ba5706ef6254748cbc7f22b_720](https://github.com/user-attachments/assets/232aa53e-b9ff-4bf1-84e7-716c4f41c1fa)

When pair successfully, CONN LED is on, indicates that the device has been paired and successfully connected.

![921f56650c5462e9eea4765b7e1374c7_720](https://github.com/user-attachments/assets/e43154ca-2e96-40c0-9fd5-ab01c8677f68)

If TouchPad disconnected for 5 seconds，or USB cable is connected，TouchPad will change to USB-wired mode automatically，CONN LED is off。

> The color of the receiver indicator leds depend on the color you actually installed.