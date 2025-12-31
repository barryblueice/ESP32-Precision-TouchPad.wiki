### **Hardware OpenSource Link：[ESP32-Precision-Touchpad](https://oshwhub.com/barryblueice/esp32-precision-touchpad)**

USB2.0 differential impedance is 90ohms, I2C single-ended impedance is 50ohms.

Impedance control standard: JLC04161H-3313, choose 1.0mm for thickness if ordering PCB.

A CH340K auto download circuit is intergrated. CH340K, ESP32 and fingerprint module are connected to the USB2513B's downstream ports.

About touchpad model chosen, I use the ELAN touchpad from Lenovo (Rev.A S8974A):

<img width="1192" height="1192" alt="image" src="https://github.com/user-attachments/assets/014f448a-b50e-4538-901f-5bbb644ee135" />

<img width="1192" height="1192" alt="image" src="https://github.com/user-attachments/assets/3507dfb6-fd19-4454-acbd-4ae351bbd272" />

And fingerprint module, You can find it by searching for keywords such as FM3483/3633/FS7605.

Apperence still modeling by SOLIDWORKS.

If actual soldering, do not solder R15, R38, R41, R42, U8.