This code work on raspberry to used simply the gpio

Tested on Raspberry pi3 model B+

## To install: 
    $ cd easy-gpio-master/
    $ sudo chmod +x install.sh 
    $ ./install.sh

Now you can use the software!
***

Use this pictures, or anyone from google, to view gpio:


![](https://i.stack.imgur.com/KL4PZ.png)

BE CAREFUL!!
**The electrical part is supposed to be correct!!!!**


**EXAMPLE**


if you want turn on the GPIO26:

    $ easy-gpio 26 1 
    >No output 
Effect: if pin 26 was LOW, now will be HIGH
        otherwise, remain LOW value

if you want switch the value of GPIO26: 

    $ easy-gpio 26 -t 
    >Pin 26 now is LOW 
Effect: if pin 26 was LOW, now will be HIGH
        otherwise, pin 26 now will be LOW (like example)


if you want read the value of GPIO26: 

    $ easy-gpio 26 
    >Value of pin is: 0 
    >The direction is: OUT
Effect: if, and only if, pin 26 was be initialized then its value will be printed

***
SIMULATE PWM

if you want simulate a pwm (note: first you have to put the magic word 'pwm')

    $ easy-gpio pwm 0.5 26 
    >Frequency: 0.50 pin: 12 pid: 20340 
    >

Where: 0.5 is the frequency. Range [0,1], step to 0.001. 
       26 is the number of gpio 
note: after this command the shell is lock. To exit press ctrl + C to send a signal SIGINT. 

If you want simulate a pwm but you don't want the lock to the shell: 

    $ easy-gpio pwm 0.5 26 & 
    >Frequency: 0.50 pin: 12 pid: 20350 

Thus, to turn-off the pwm: 

    $ kill -9 20350

Where the "20350" is the PID to the process which running in order to generate the PWM.

If you want read all initialized GPIO:

    $ easy-gpio -r
    >    +----- GPIO ----+----- VALUE ----+---- DIRECTION -------+
    >    |       26      |        1       |        out           |
    >    |       16      |        0       |        out           |
    >    |       12      |        0       |        out           |
    >    |       20      |        1       |        in            |
    >    |       5       |        1       |        in            |
    >    |       19      |        0       |        out           |
    >    |       25      |        0       |        out           |
    >    |       13      |        1       |        out           |
    >    |       21      |        0       |        out           |
    >    |       6       |        0       |        out           |
    >    +---------------+----------------+----------------------+
Note: when you turn-on your raspberry, by default, you should not see any items in this table because all the GPIOs are **not initialized**. 

If you want initialized a GPIO only (without modify the GPIO):

    $ easy-gpio -i 26 in
    >
Note that the software required the desired direction which could be "in" or "out".

Of course, this command is exactly equivalent then:
  
    $ easy-gpio 26 0
    >
because the problem of initialized is autonomously solved by this command.

