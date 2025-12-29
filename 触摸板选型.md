根据Windows文档可以确定，主要的Windows精确式触摸板可以通过四种总线类型与主机进行连接：

- USB HID
- I2C HID
- SPI HID
- 第三方私有HID设备

由于是自制，所以USB HID和第三方直接不考虑，就只剩下I2C和SPI了。

其实这两类在笔记本上很常见，但找到一块合适的触摸板有点难，需要找到合适的。

通过一篇13年前的文章，我得知了来自ELAN Technology的触摸板能够支持标准的Microsoft HID over I2C Protocol：

<img width="617" height="386" alt="image" src="https://github.com/user-attachments/assets/fc02d56d-d94c-4f89-8acc-31b7dddb31ff" />

选择范围瞬间缩小了不少。

最后敲定了用那个联想的ELAN触摸板。