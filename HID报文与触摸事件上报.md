首先是手指滑动。

我在usb descriptor中定义了五个手指，单个手指的定义如下：

```
0x85, REPORTID_TOUCHPAD,            //   REPORT_ID (Touch pad)
0x09, 0x22,                         //   USAGE (Finger)
0xa1, 0x02,                         //   COLLECTION (Logical)
0x15, 0x00,                         //       LOGICAL_MINIMUM (0)
0x25, 0x01,                         //       LOGICAL_MAXIMUM (1)
0x09, 0x47,                         //       USAGE (Confidence)
0x09, 0x42,                         //       USAGE (Tip switch)
0x95, 0x02,                         //       REPORT_COUNT (2)
0x75, 0x01,                         //       REPORT_SIZE (1)
0x81, 0x02,                         //       INPUT (Data,Var,Abs)
0x95, 0x01,                         //       REPORT_COUNT (1)
0x75, 0x02,                         //       REPORT_SIZE (2)
0x25, 0x02,                         //       LOGICAL_MAXIMUM (2)
0x09, 0x51,                         //       USAGE (Contact Identifier)
0x81, 0x02,                         //       INPUT (Data,Var,Abs)
0x75, 0x01,                         //       REPORT_SIZE (1)
0x95, 0x04,                         //       REPORT_COUNT (4)
0x81, 0x03,                         //       INPUT (Cnst,Var,Abs)
0x05, 0x01,                         //       USAGE_PAGE (Generic Desktop)
0x15, 0x00,                         //       LOGICAL_MINIMUM (0)
0x26, 0xff, 0x0f,                   //       LOGICAL_MAXIMUM (4095)
0x75, 0x10,                         //       REPORT_SIZE (16)
0x55, 0x0e,                         //       UNIT_EXPONENT (-2)
0x65, 0x13,                         //       UNIT(Inch,EngLinear)
0x09, 0x30,                         //       USAGE (X)
0x35, 0x00,                         //       PHYSICAL_MINIMUM (0)
0x46, 0x90, 0x01,                   //       PHYSICAL_MAXIMUM (400)
0x95, 0x02,                         //       REPORT_COUNT (2)
0x81, 0x02,                         //       INPUT (Data,Var,Abs)
0x46, 0x13, 0x01,                   //       PHYSICAL_MAXIMUM (275)
0x09, 0x31,                         //       USAGE (Y)
0x81, 0x02,                         //       INPUT (Data,Var,Abs)
0x05, 0x0d,                         //       USAGE_PAGE (Digitizers)
0x15, 0x00,                         //       LOGICAL_MINIMUM (0)
0x25, 0x64,                         //       LOGICAL_MAXIMUM (100)
0x95, 0x02,                         //       REPORT_COUNT (2)
0x09, 0x48,                         //       USAGE (Width)
0x09, 0x49,                         //       USAGE (Height)
0x81, 0x02,                         //       INPUT (Data,Var,Abs)
0xc0,                               //    END_COLLECTION
```

最后通过每Frame来上报PTP，通过下面的报文格式：

```c
typedef struct __attribute__((packed)) {
    finger_t fingers[5];   // 每个手指信息
    uint16_t scan_time;    // 时间戳
    uint8_t contact_count; // 当前活跃手指数量
    uint8_t buttons;       // 按键状态
} ptp_report_t;

typedef struct __attribute__((packed)) {
    uint8_t tip_conf_id;  // Tip switch, Confidence, Contact ID
    uint16_t x;           // X 坐标
    uint16_t y;           // Y 坐标
} finger_t;
```

通过微软官方的验证工具[DigiInfo](https://download.microsoft.com/download/C/8/7/c8729e82-feca-482b-801d-f65979615003/digiinfo-19h1.zip)抓取相关报文后，可以看到手势由多Frame组成：

<img width="919" height="592" alt="image" src="https://github.com/user-attachments/assets/c50e5eae-0866-4a70-8475-50fdc60b4a67" />

***

而关于触摸板的物理按键，因为在板上只有一个按键，所以如果按下的时候，报文格式是这样的：

```
0E 00 04 03 60 02 93 08 E6 38 01 81 1C 63 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

未按下的时候：

```
0E 00 04 03 60 02 93 08 E6 38 01 80 1C 63 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

根据报文可知，第11位字节发生了变化（`0x80`→`0x81`）

所以最后我根据第11位字节向电脑发送触摸板button按下事件，同时发送XY坐标，让系统判断当前按下的是左键还是右键。