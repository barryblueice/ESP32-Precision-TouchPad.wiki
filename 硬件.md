### **硬件开源地址：[基于ESP32的Windows精确式触摸板](https://oshwhub.com/barryblueice/esp32-precision-touchpad)**

USB2.0差分阻抗90Ω，I2C总线单端阻抗50Ω。

阻抗管控标准：JLC04161H-3313。打板请选择板厚1.0.

板上自带CH340K自动下载电路，通过USB2513B连接ESP32、指纹模块与CH340K。

触摸板请选择板号Rev.A S8974A的联想ELAN触摸板（主控方案来自义隆 33370A），某宝大概35一个：

<img width="1192" height="1192" alt="image" src="https://github.com/user-attachments/assets/014f448a-b50e-4538-901f-5bbb644ee135" />

<img width="1192" height="1192" alt="image" src="https://github.com/user-attachments/assets/3507dfb6-fd19-4454-acbd-4ae351bbd272" />

指纹模块直接关键词搜FM3483/3633/FS7605，黄鱼20一个。

<img width="1240" height="2772" alt="image" src="https://github.com/user-attachments/assets/1116a455-38a5-4308-ad9d-dc943ff54bb6" />

外壳目前还在绘制中。

如果实际焊接，不需要焊接R15、R38、R41、R42、U8。