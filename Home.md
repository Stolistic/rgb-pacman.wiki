Welcome to the rgb-pacman wiki!

This is an Arduino based project for a simple dungeon crawl that uses a 8x8 RGB matrix as a display.

![Image of Matrix Board](http://www.stolistic.com/github/matrix.jpg)

The board has four 74HC595 shift registers that control the output to the RGB matrix for the three colors and the rows.  Each color uses one bit, so we end up with a 3-bit color scheme or 8 unique colors.
