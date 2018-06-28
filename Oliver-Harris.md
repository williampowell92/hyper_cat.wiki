Monday 25th June

- We decided to build a side scrolling platform game in a Javascript single page web application.
- Individually we did our research.  Between us we watched MRC's video on building space invaders in 30 minutes and various other videos on building a game in Javascript.
- We decided our MVP should be a block which can move left and right along the bottom of a screen, with the ability to jump up and onto a platform.
- We realised by just playing about with what we could do we could build our MVP quite easily, however this was quickly written code of a poor standard and wasn't test driven.


Tuesday
Today we faced the challenge of reverse testing the code we had written the day before. There was a strong determination within the team to TDD everything but the idea of testing code that was so foreign from anything we'd written before was daunting.

Basically, we knew the code to write, we didn't know how to write the tests.

Our goal for the day was to finish our MVP, and we managed to get around 50% done, perhaps more.

On the plus side I learned a lot.

Furthered my knowledge on stubbing dependencies, and how to spy in jasmine. TDD'ing also gave deeper insight into the code which I already felt comfortable I knew. And discovered that keyCode's were getting depreciated.

We managed to achieve 100% coverage on what we've written so far.

What we achieved:

setting up the project
game.js
half of index.js
keylogger.js
Goals for Wednesday

create a platform with collision
finish index.js
player.js
and debug
Websites: html keycodes: http://keycode.info/

jasmine spy cheatsheet: http://tobyho.com/2011/12/15/jasmine-spy-cheatsheet/

Wednesday
- We worked on creating a player which can move around a screen.
- Again the difficulty came around testing, specifically on mocking the keyboarder.  After spending some time trying to work out how to mock a new keyboarder which checks that the isDown function is true which takes an argument of the key which s pressed down we realised it was a very tricky task and would be easier to change the keyboarder.  This would also make the code more readable.
- We ended up with an isDown function for each key, so isRightKeyDown for example, which would return true or false.
- After resolving this, the rest of the player was a lot more simple.  