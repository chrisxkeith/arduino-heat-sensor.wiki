git clone https://github.com/chrisxkeith/arduino-heat-sensor.git

Microsoft Store > Arduino (IDE) (_or_ Visual Studio Code > Arduino Community Edition, but may not work)

### Add board definition

File > Preferences > Additional Board Manager URL

https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json 

### Pick board

Tools > Board: [whatever] > Boards Manager > *[give it a minute]* > Sparkfun Apollo3 > Install > *[give it a while]* > Close

Tools > Board: [whatever] > Sparkfun Apollo3 > Sparkfun Redboard Artemis (or ... Artemis Nano, or whichever)

### Install libraries

Sketch > Include Library > Manage Libraries... > *[give it a minute]* > *type into search bar*

u8g2 : https://github.com/olikraus/u8g2/wiki/u8g2install v2.32.15

GridEYE : https://github.com/sparkfun/SparkFun_GridEYE_Arduino_Library v1.0.0

Qwiic OLED : ...

Sparkfun OpenLog

### Pick port

On Linux, disable BRLTTY : [https://www.reddit.com/r/pop_os/comments/uf54bi/how_to_remove_or_disable_brltty/](https://www.reddit.com/r/pop_os/comments/uf54bi/how_to_remove_or_disable_brltty/)

Tools > Port > [Pick live port]

_Verify by plugging the USB cable and bringing up the Serial Monitor._
