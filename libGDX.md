**#29APR2015**
My Style (AM Design)
This is a standard design which i follow while creating game using libgdx.

Main Class: It contains public static void main method. You can include configuration using LwjglApplicationConfiguration, if you like. Then call you application/game starter class using LwjglApplication.

Game Starter Class: This class will extends Game (libgdx API) class. It is easier to initialize all resources, variables and screens etc in this class and keep a track on it. Also keep a instance of this class in all of your game class to access common game resources and methods etc. Example: GbitsGame class.

First Screen Class: This will be the first screen which will be called from Game Starter class. From this screen you can switch on to other sceens as required. For example MainMenuScreen class. It can also be used to create stages which can be used further to add various actors. For example StageScreen class.

Other Screens/Class: There could be other screens or actors can be added using different classes.
It is easier way to handle variou screens simultaneously. 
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