This page details: 1) motor's electrical wiring, 2) speed signaling, 3) turning and steering, 4) user input (joystick, microcontroller, etc), 5) spatial navigation, and related topics



# Hubmotor + Skateboard Controller (Done!)

It was easy to hook batteries up to the [ESCs](https://www.aliexpress.com/item/32954867113.html), use the included controllers, and go!

We could even ride it.
(TODO upload the video and link here)

![](img/dejavu.png)



# ESC + RC Remote Controller

Use RC Remote or Arduino to control [ESC](https://www.aliexpress.com/item/32995863622.html).

This is because we need to know the most important details of controlling the hub motors.
In the future one might want the possibility of controlling from _any_ user input (phone, computer, rc remote, etc).



# User input -> Wheels control

Do the math.
How does input values (e.g. joystick) translate to 2 wheels capable of different speeds and directions?

Thoughts:
For a 2D input of `ix,iy ∈ [-1.0, 1.0] | x²+y²=1` how do we map it to `ox,oy ∈ [-1.0, 1.0]`?

    f(-1,    0)    ?= [  -1, 1]
    f( 0,    1)    ?= [   1, 1]
    f( 0.71, 0.71) ?= [ 0.5, 1]

And how do we best make these parameters tweakable to ones taste?



# Sensors + Wall Detect

Slam a bunch 'o sensors around all sides and detect when you hit a wall.

This is a first step in making a fun autonomous vehicle!



# TODOs

* Control logic interface:
  Joystick input translate to to wheels (rotate around own axis etc)
* Motor controller actuation:
  Rollin' rollin' rollin', use remote controller and let it rip
* Map room using vectors
