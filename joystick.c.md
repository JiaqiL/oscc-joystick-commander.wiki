## joystick.c

它是对`SDL2`的封装，主要是通过`SDL2`，来获取`JoyStick`的当下信息。

主要的功能有：

|函数名|功能|
|---|---|
|joystick_open||
|joystick_close||
|joystick_update||
|joystick_get_axis(unsigned long axis_index, int * const position)|通过轴的索引，拿到当前这个轴的位移信息。|