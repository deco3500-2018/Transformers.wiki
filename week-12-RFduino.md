# Set Up
In order to achieve our concept, we set up two device in two file of Arduino named social_host and social_device. Then we initiaized the Rfdunio in two file. Like below:

`device_t role = DEVICE0;`

`device_t role = HOST;`

Then we set up the three light in social_device.

`int red_led = 2;`

`int green_led = 3;`

`int blue_led = 4;`
 
`int current_led = red_led;`
 
`char ledToSend = 0;`

Next, we set up three pinmode for pressing in two file. Like:

`void setup()`
`{`
  `pinMode(button_a, INPUT);`
 
  `pinMode(red_led, OUTPUT);`

  `pinMode(green_led, OUTPUT);`

  `pinMode(blue_led, OUTPUT);`

## Red Light
![](https://github.com/deco3500-2018/Transformers/blob/master/images/red.jpeg?raw=true)

## Green Light
![](https://github.com/deco3500-2018/Transformers/blob/master/images/green.jpeg?raw=true)

## Blue Light
![](https://github.com/deco3500-2018/Transformers/blob/master/images/blue.jpeg?raw=true)

# Screen
![](https://github.com/deco3500-2018/Transformers/blob/master/images/WechatIMG800.jpeg?raw=true)