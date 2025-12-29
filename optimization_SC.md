- **DeadZone（触控死区）：**

```
#define TAP_DEADZONE 20
...
int dx = abs((int)rx - (int)origin_x[id]);
int dy = abs((int)ry - (int)origin_y[id]);

if (dx > TAP_DEADZONE && dy > TAP_DEADZONE) {
    current_state.fingers[id].x = origin_x[id];
    current_state.fingers[id].y = origin_y[id];
} else {
    current_state.fingers[id].x = fx;
    current_state.fingers[id].y = fy;
}
```

通过触控死区判定消除轻微抖动，避免手指刚接触时Windows误判为移动。
如果手指移动距离 > DeadZone Threshold，则返回原点坐标。

***

- **一阶滤波（低通滤波）：**

一阶滤波公式：y_new = $\alpha$ * $x_\text{current}$ + (1 - $\alpha$) * $y_\text{last}$

其中：
- $y_\text{new}$：滤波后的当前值  
- $x_\text{current}$：当前输入值  
- $y_\text{last}$：上一帧滤波值  
- $\alpha$：滤波系数（0~1），数值越大响应越快

dynamic_alpha根据距离动态调整：

- 当手指移动距离大（快速移动）时，α高→快速响应
- 当手指移动距离小（微小抖动）时，α低→平滑处理

通过一阶滤波保证手指移动平滑、视觉体验好，同时避免触控板抖动导致鼠标抖动。