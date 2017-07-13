This Rainbow Shield is used to drive the LEDs components,such as the [http://www.elecrow.com/display-c-77/led-matrix-c-77_100/60mm-square-88-led-matrix-super-bright-rgb-p-241.html](1) or the [http://www.seeedstudio.com/depot/rainbow-cube-kit-assembled-p-998.html?cPath=138](2).With the help of Arduino/Crowduino,this shield can drive a max of 192 single color LEDs,or 64 RGB LEDs,it uses two MY9221 chips,which is 12-channels(R/G/B X 4) constant current Adaptive Pulse Density Modulation(APDM),and with the professional multiplexed LED driver library and the related power supply circuit,you can easily control your LED squares to create your idea patterns.

![1](https://www.elecrow.com/wiki/images/thumb/e/e8/Rainbow.jpg/400px-Rainbow.jpg)

Features:

Provides 3 x 16 pins header for connecting multiplexed LEDs.Compatible with the 60mm or 40mm LED matrix.

Constant current (20.8 mA) LEDs driver.

Can drive 8 x 8 RGB LED Matrix or 192 single LEDs.

Built in 5v/1 Ampere voltage regulator.

Driven directly by Arduino/Crowduino.

Specification:

Min operating voltage:4.5v;     Max operating voltage:5.5v;

Each Channel Current:20.8 mA;

Maximum of RGB LED:64 PCS;

VCC Circle:8.

Interface:

![2](https://www.elecrow.com/wiki/images/thumb/1/14/Rainbow_Shield_Hardware2.jpg/600px-Rainbow_Shield_Hardware2.jpg)

Usage:

Hardware installation motors:

Plug the rainbow shield to your arduino/crowduino. And then connect the RGB square to rainbow shield,the 48mm square or 60mm square would be both OK:

![4](https://www.elecrow.com/wiki/images/thumb/c/c2/Rainbow_Shield6.jpg/400px-Rainbow_Shield6.jpg)

![5](https://www.elecrow.com/wiki/images/thumb/4/4e/Rainbow_Shield5.jpg/400px-Rainbow_Shield5.jpg)

Programming

Let us get start,with some simple example with RGB LED Square.First,download the Rainbow Shield library and unzip this library to yuor Arduino IDE\\arduino\libraries

Example 1

1.Upload the example:drawChar.ino to your arduino/crowduino , about how to upload the codes to arduino, please refer to[http://www.elecrow.com/wiki/index.php?title=How_to_install_the_librarys_and_upload_programs_to_Arduino](3)

#include <Rainbowduino.h>

void setup()
{
  Rb.init();
}
unsigned char x,y,z;
void loop()
{
  for(int i= 0x20; i<=0x7E; i++) //generates ASCII value of all printable characters
  {
     Rb.drawChar(i,0,1,random(0xFFFFFF)); 
     delay(500);
     Rb.blankDisplay();
  } 
}

2.In this example,the Rainbow Shield drives the RGB square display ASCII value from 0x20(Space) to 0x7E(~) and updates every 0.5 seconds. you can refer to Rainbowduino.cpp in the library to know more about the functions such as the drawChar()/blankDisplay().

![5](https://www.elecrow.com/wiki/images/thumb/f/f3/Rainbow_Shield_display1.jpg/500px-Rainbow_Shield_display1.jpg)

![6](https://www.elecrow.com/wiki/images/thumb/6/6c/Rainbow_Shield_display2.jpg/500px-Rainbow_Shield_display2.jpg)

Example 2

1.Upload some other examples,such as the shapes.ino

#include <Rainbowduino.h>

void setup()
{
  Rb.init();
}

unsigned char x,y,z;

void loop()
{

     Rb.drawCircle(3, 4, 3, 0xFF0000); // draw a red circle of radius 3 at (3,4).
     delay(1000);
     Rb.blankDisplay();
  
     Rb.fillCircle(3, 4, 2, 0x0000FF); // draw a filled blue circle of radius 2 at (3,4).
     delay(1000);
     Rb.blankDisplay();

     Rb.drawLine(0, 0, 7, 7, 0x00FF00); // draw a line from (0,0) to (7,7).
     delay(1000);
     Rb.blankDisplay();

     Rb.drawVerticalLine(0, 0, 7, random(0xFFFFFF)); // draw a vertical line from (0,0) of length 7 pixels
     delay(1000);
     Rb.blankDisplay();

     Rb.drawHorizontalLine(0, 0, 7, random(0xFFFFFF)); // draw a horizontal line from (0,0) of length 7 pixels
     delay(1000);
     Rb.blankDisplay();

     Rb.drawRectangle(0, 0, 4, 6, random(0xFFFFFF)); // draw a rectangle line from (0,0) of length 4 and width 6 pixels
     delay(1000);
     Rb.blankDisplay();

     Rb.fillRectangle(0, 0, 7, 7, random(0xFFFFFF)); // draw a filled rectangle line from (0,0) of length and width 7 pixels
     delay(1000);
     Rb.blankDisplay();
  
}

In this example,the Rainbow Shield drives the square  to dispaly differenet sharps&lines, with the function:drawLine()&drawVerticalLine()&drawRectangle()..., ready to draw your own pictures with these given functions? refer to the library source code: Rainbowduino.cpp!

![7](https://www.elecrow.com/wiki/images/thumb/7/74/Rainbow_Shield_display3.jpg/500px-Rainbow_Shield_display3.jpg)

![8](https://www.elecrow.com/wiki/images/thumb/f/fb/Rainbow_Shield_display4.jpg/500px-Rainbow_Shield_display4.jpg)

![9](https://www.elecrow.com/wiki/images/thumb/8/89/Rainbow_Shield_display5.jpg/500px-Rainbow_Shield_display5.jpg)






