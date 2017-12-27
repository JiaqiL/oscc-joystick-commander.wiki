## joystick.c

它是对`SDL2`的封装，主要是通过`SDL2`，来获取`JoyStick`的当下信息。

主要的功能有：

|函数名|功能|
|---|---|
|joystick_open||
|joystick_close||
|joystick_update||
|joystick_get_axis(unsigned long axis_index, int * const position)|通过轴的索引，拿到当前这个轴的位移信息。|
|joystick_get_button(unsigned long button_index, unsigned int * const button_state)|通过按键的索引，拿到该按键的状态，即是否按下(pressed)|


## commander.c

`JoyStick`这个例子中，用到的按键和轴如下：

|操作|对应的手柄按键或轴|解释|
|--|--|------|
|JOYSTICK_AXIS_THROTTLE|SDL_CONTROLLER_AXIS_TRIGGERRIGHT|加速操作，对应的按键是SDL封装的TRIGGERRIGHT。|
|JOYSTICK_AXIS_BRAKE|SDL_CONTROLLER_AXIS_TRIGGERLEFT|刹车操作，对应的按键是SDL封装的TRIGGERLEFT。|
|JOYSTICK_AXIS_STEER|SDL_CONTROLLER_AXIS_LEFTX|转向操作，对应的轴是SDL封装的AXIS_LEFT的X部分。即，转向只有左右转，对应了左摇杆在X轴方向上的位移。|