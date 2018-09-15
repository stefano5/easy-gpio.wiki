This code work on raspberry to used simply the gpio

Tested on Raspberry pi3 model B+

## To install: 

    $ sudo chmod +x install.sh 
    $ ./install.sh

Now you can use the free software!
***

**EXAMPLE**


if you want turn on the GPIO26:

    $ easy-gpio 26 1 
    >No output 

if you want switch the value of GPIO26: 

    $ easy-gpio 26 -t 
    >Pin 26 now is LOW 

if you want read the value of GPIO26: 

    $ easy-gpio 26 
    >Value of pin is: 0 
    >The direction is: OUT

***
SIMULATE PWM

if you want simulate a pwm 

    $ easy-gpio pwm 0.5 26 
    >Frequency: 0.50 pin: 12 pid: 20340 
    >

Where: 0.5 is the frequency. Range [0,1], step to 0.001. 26 is the number of gpio
note: after this command the shell is lock. To exit press ctrl + C to send a signal SIGINT.

If you want simulate a pwm but you don't want the lock to the shell: 

    $ easy-gpio pwm 0.5 26 & 
    >Frequency: 0.50 pin: 12 pid: 20350 

Now to turn-off the pwm: 

    $ kill -2 20350

Where the "20350" is a PID to the process PWM.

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
