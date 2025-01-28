L298N board

[Reference](https://howtomechatronics.com/tutorials/arduino/arduino-dc-motor-control-tutorial-l298n-pwm-h-bridge/)

![image](https://github.com/user-attachments/assets/0fc7009a-8abc-4e78-9963-589aa081972d)

### Power Jumpers
Note that the module has an onboard 5V regulator which is either enabled or disabled using a jumper.  
If the motor supply voltage is up to 12V we can enable the 5V regulator **and the 5V pin can be used as output**, for example for powering our Arduino board.   
But if the motor voltage is greater than 12V we must disconnect the jumper because those voltages will cause damage to the onboard 5V regulator. In this case the 5V pin will be used as input as we need connect it to a 5V power supply in order the IC to work properly.

![image](https://github.com/user-attachments/assets/7387c21d-08ce-4b00-bf61-2c70f13acd20)

### Motor Enable Jumpers
The Enable A and Enable B pins are used for enabling and controlling the speed of the motor. If a jumper is present on this pin, the motor will be enabled and work at maximum speed, and if we remove the jumper we can connect a PWM input to this pin and in that way control the speed of the motor. If we connect this pin to a Ground the motor will be disabled.

![](https://howtomechatronics.com/wp-content/uploads/2017/08/L298N-Block-Diagram-Current-Flow-How-It-Works.png)

### Motor Input Pins

The Input 1 and Input 2 pins are used for controlling the rotation direction of the motor A, and the inputs 3 and 4 for the motor B. Using these pins we actually control the switches of the H-Bridge inside the L298N IC. If input 1 is LOW and input 2 is HIGH the motor will move forward, and vice versa, if input 1 is HIGH and input 2 is LOW the motor will move backward. In case both inputs are same, either LOW or HIGH the motor will stop. The same applies for the inputs 3 and 4 and the motor B.

### Using an ESP32 with the motor driver.

[Reference](https://randomnerdtutorials.com/esp32-dc-motor-l298n-motor-driver-control-speed-direction/)

