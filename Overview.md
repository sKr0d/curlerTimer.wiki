curlerTimer was created as a way to turn on my wife's hot rollers so they were hot when she got out of bed in the morning, and so that they would turn off when she went to work.

The basic operation, is that a timer turns on the power to the curlers at a preset time, and then turns them off at another preset time.

So, you think about the timers that turn on and off lights at preset times in your house.  In fact, we started there. We had three major issues with that.  First, when we lost power to the house, the time was wrong. Second, it was only a daily timer, so the curlers turned on every weekend. Third, it was difficult to override the timer and turn them on manually.

We moved on to [Version 3](https://github.com/sKr0d/trinket-timer) with a Arduino based timer [Adafruit Trinket](https://www.adafruit.com/products/1501) with a [real time clock](https://www.adafruit.com/products/255) and a relay. This worked pretty well, but was difficult to update the timer, since it required a new code push, and the same for daylight savings time.  Since the clock was set by hand, and not some sort of time reference, it was easy for the programming code to be wrong, and then the clock was wrong.  Lastly, the relay was loud enough that it caused us to wake up when it clicked on.

The mechanical relay was replaced with a solid state relay, and that solved the noisy click issue, and the programming continued.

As time moved on, my wife was pretty happy with the device and relied on it every day to help her make her hair beautiful. But now, she introduced a flat iron and was constantly leaving it on when she went to work.  She didn't need it every day, so it didn't make sense to simple add it to the same outlet as the curlers.  Instead, I would need another input switch and an output.  The [Adafruit Trinket](https://www.adafruit.com/products/1501) did not have enough GPIO ports, so I had to go back to the laboratory and come up with a new design.

Version 4 was designed around a [Raspberry Pi](https://www.adafruit.com/products/998), and added a [TFT Display](https://www.adafruit.com/product/1983) so I could display the weather and the New Jersey Transit train schedule so she would know if the train was on time or not. I spent months on this project, learning to display stuff in PyGame and building an interface to Weather Underground and trying to figure out how to get the next train from NJ Transit. In the end, I had too many issues powering the USB Wifi module, and I wasn't happy with the PyGame trickery, so version 4 never left the bench.

Version 5 is where we are today!
