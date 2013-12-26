Let's explore some basic game levels to understand the features of LibLOL.  These example levels appear in the LibLOL source code in the MyLolGame.java file.

## Levels 1 - X
In these levels, we are going to use the greenball.png and mustardball.png images, and the arial.ttf font.  Be sure to register the images in your `nameResources()` method, and make sure all three files are in your android game's assets folder.

### Level 1
Our first level is going to consist of a green ball that moves according to the tilt of the screen, and a mustard ball that the green ball must reach.  When the player clicks on the "level 1" button, this level starts immediately.  When the player wins, the default message (as specified in Config.java) will be displayed.

If you wish to test this code without a phone, you can use the arrow keys to simulate tilt.  Also, note that it is easy to lose the ball... if you do, press back on the phone (or escape on the keyboard) to go back to the level chooser.

        /*
         * In this level, all we have is a hero (the green ball) who needs to
         * make it to the destination (a mustard colored ball). The game is
         * configured to use tilt to control the hero.
         */
        if (whichLevel == 1) {
            // set the screen to 48 meters wide by 32 meters high
            Level.configure(48, 32);
            // there is no default gravitational force
            Physics.configure(0, 0);

            // in this level, we'll use tilt to move some things around. The
            // maximum force that tilt can exert on anything is +/- 10 in the X
            // dimension, and +/- 10 in the Y dimension
            Tilt.enable(10, 10);

            // now let's create a hero, and indicate that the hero can move by
            // tilting the phone.
            Hero h = Hero.makeAsCircle(4, 17, 3, 3, "greenball.png");
            h.setMoveByTilting();

            // draw a circular destination, and indicate that the level is won
            // when the hero reaches the destination
            Destination.makeAsCircle(29, 26, 1, 1, "mustardball.png");
            Score.setVictoryDestination(1);
        }
By changing the values that are given to each method, you can change the initial position of the hero and destination, and their sizes.  You can also adjust the sensitivity of the tilt mechanism.  There is one peculiarity to mention: we configure the level as being 48 meters wide by 32 meters high.  This is no accident.  In our Config.java file, we specified that the screen should always be 480x320 pixels (LibLOL then scales the game to whatever screen size is present).  LibLOL assumes a 10:1 pixel to meter ratio.

### Level 2
We're not going to change much, yet, but it would be good to make the game a little bit more enjoyable.  Let's add a bounding box around the outside of the screen, so that the green ball can't roll away into infinity.  Let's also add some text when the level starts, and change the text when the level ends.

        /*
         * In this level, we make the play a bit smoother by adding a bounding
         * box and changing the way that LibLOL interacts with the player
         */
        else if (whichLevel == 2) {
            // start by setting everything up just like in level 1
            Level.configure(48, 32);
            Physics.configure(0, 0);
            Tilt.enable(10, 10);
            Hero h = Hero.makeAsCircle(4, 17, 3, 3, "greenball.png");
            h.setMoveByTilting();
            Destination.makeAsCircle(29, 26, 1, 1, "mustardball.png");
            Score.setVictoryDestination(1);

            // add a bounding box so the hero can't fall off the screen
            Util.drawBoundingBox(0, 0, 48, 32, "red.png", 0, 0, 0);

            // change the text that we display when the level is won
            PostScene.setDefaultWinText("Good job!");

            // add a pop-up message that shows for one second at the
            // beginning of the level
            PreScene.addText("Reach the destination\nto win this level.", 50, 50, 255, 255, 255,
                    "arial.ttf", 32);
            PreScene.addImage("red.png", 50, 50, 10, 1);
        }
Notice that we can draw pictures and text wherever we want on the pop-up scene.  As an example, we add a simple red square.  Much more can be done.