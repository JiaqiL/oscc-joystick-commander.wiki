# joystick.c

它是对`SDL2`的封装，主要是通过`SDL2`，来获取`JoyStick`的当下信息。

主要的功能有：

|函数名|功能|
|---|--------|
|`joystick_open`||
|`joystick_close`||
|`joystick_update`||
|`joystick_get_axis(unsigned long axis_index, int * const position)`|通过轴的索引，拿到当前这个轴的位移信息。|
|`joystick_get_button(unsigned long button_index, unsigned int * const button_state)`|通过按键的索引，拿到该按键的状态，即是否按下(pressed)|


# commander.c

这里通过对`OSCC`的调用，实现了对汽车的控制，如加速、减速、转向。

本例用到的按键和摇杆如下：

|操作|对应的手柄按键和摇杆|解释|
|--|--|----------|
|`JOYSTICK_AXIS_THROTTLE`|`SDL_CONTROLLER_AXIS_TRIGGERRIGHT`|加速操作，对应的按键是`SDL`封装的`TRIGGERRIGHT`。|
|`JOYSTICK_AXIS_BRAKE`|`SDL_CONTROLLER_AXIS_TRIGGERLEFT`|刹车操作，对应的按键是`SDL`封装的`TRIGGERLEFT`。|
|`JOYSTICK_AXIS_STEER`|`SDL_CONTROLLER_AXIS_LEFTX`|转向操作，对应的摇杆是`SDL`封装的`LEFT`的`X`部分。即，转向只有左右转，对应了左摇杆在`X`轴方向上的位移。|
|`JOYSTICK_BUTTON_ENABLE_CONTROLS`|`SDL_CONTROLLER_BUTTON_START`|`START`按键，按了之后就开启了控制模式，即`control_enabled == true`。|
|`JOYSTICK_BUTTON_DISABLE_CONTROLS`|`SDL_CONTROLLER_BUTTON_BACK`|`BACK`按键，按了之后就关闭了控制模式，即`control_enabled == false`。|


# 逻辑主干

在`main`的主循环里，不断地调用函数`check_for_controller_update`。在该函数里：

首先更新设备：`joystick_update`。

接着检查`START`、`BACK`按键是否有被按下。

接着，执行`command_brakes`、`command_throttle`、`command_steering`三个函数，来实现车辆控制。如果`control_enabled == false`，那么三个函数将不执行任何代码。

# 细节实现1

`commander_enabled`描述了当前这个`commander`模块是否启用。基本就是`init`之后启用，`close`之后停用。

`control_enabled`描述了是否开始进行控制。如果为`false`，那么操作也是无效的。手柄操作无效这种场景主要发生在，当司机操作方向盘的时候。即，当发生了`Operator override`（[链接](https://github.com/PolySync/oscc/wiki/Firmware-Steering#faults)）。

控制它的函数：

|函数名||
|--|--|
|`commander_disable_controls`||
|`commander_enable_controls`||

# 细节实现2

具体到`command_steering`函数：
```
        // 拿到当前的手柄位置信息
        return_code = get_normalized_position( JOYSTICK_AXIS_STEER, &normalized_position );

        // 和之前的位移数据做加权平均
        average = calc_exponential_average(
                  average,
                  normalized_position,
                  STEERING_FILTER_FACTOR);

        // 发送到`OSCC`中进行实际的操控
        // use only 20% of allowable range for controllability
        return_code = oscc_publish_steering_torque( average * STEERING_RANGE_PERCENTAGE );
```



它首先拿到当前的手柄位置信息：`get_normalized_position`。和之前的位移数据取一个平均值：`calc_exponential_average`，就把它发送到`OSCC`中进行实际的操控：`oscc_publish_steering_torque`。也就是说，它这里直接把位移和力矩做了简单的映射，就发送到了`OSCC`。



