**#25JAN2015**

Screen and Game Class in libGDX:
[Here](https://code.google.com/p/libgdx-users/wiki/ScreenAndGameClasses)
(Gbits is build on using above concept)

**Stage**
[Here](https://github.com/libgdx/libgdx/wiki/Scene2d)

The Stage class has a camera, SpriteBatch, and a root group and handles drawing the actors and distributing input events.

Stage is an InputProcessor. When it receives input events, it fires them on the appropriate actors.

Stage.draw and Stage.act method will call its actors draw and act method too.

Table, this is a special type of Actor that has a funky setClip(true) function, it means that anything outside the bounds of the TrafficGame won't be drawn. Remember that we don't allow the aspect ratio to be stretched, clipping means we won't have actors spilling out over our nice black letterboxing bars. I think this is probably abusing tables, it's no doubt not what they were really meant for, but I think it's a great little hack and am more than happy with the results!



#26 JAN 2015

Stage.draw()  method will call draw(Batch b, float f) method of each of its Actors or Tables.
If you are adding more Actors in your Table. Then you have to call super.draw(Batch b, float f) again to draw Actors within it.