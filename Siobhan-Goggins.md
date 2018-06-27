## Tuesday 

Today we faced the challenge of reverse testing the code we had written the day before. There was a strong determination within the team to TDD everything but the idea of testing code that was so foreign from anything we'd written before was daunting.

Basically, we knew the code to write, we didn't know how to write the tests. 

Our goal for the day was to finish our MVP, and we managed to get around 50% done, perhaps more.

On the plus side I learned a lot. 

Furthered my knowledge on stubbing dependencies, and how to spy in jasmine.
TDD'ing also gave deeper insight into the code which I already felt comfortable I knew.
And discovered that keyCode's were getting depreciated.

We managed to achieve 100% coverage on what we've written so far.

What we achieved:
1. setting up the project
2. game.js 
3. half of index.js
4. keylogger.js

Goals for Wednesday 
1. create a platform with collision
2. finish index.js
3. player.js 
4. and debug

Websites:
html keycodes: http://keycode.info/

jasmine spy cheatsheet: http://tobyho.com/2011/12/15/jasmine-spy-cheatsheet/

## Wednesday

Oh mai gawd , how can 15 lines of code need 48lines of test code (and that after we refactored and removed around 4 additional tests)... this was the scenario for Index.js and IndexSpec.js.

We suffered again today from the slowness of TDD'ing, but that was offset by a great learning experience for the entire team, and the end product was we were able to render a rectangle (actor) onto a blank canvas that had the ability to jump and move.

I gained today a greater understanding of spies, which I did understand to a point before but feared them and had never needed to implement to such a degree, and therefore missed out on their awesome power, and the order you should chain spies.

In essence, I discovered you can essentially mock anything and everything, and once you disassociate yourself from the apprehension of mocking something that you have no experience in, it just becomes the same ole'. I for one struggled to disassociate from the apprehension but this project has ways to go and I can practice my new found understanding in earnest.

We were also introduced to the concept of factory pattern functions by Mark, our morning coach, to aid mocking dependencies in our classes, specifically our IndexSpec.js test.

In our IndexSpec.js we needed needed to mock Game class, where we pass a new player instance into its constructor. The problem was the function we created to do this in our tests had its own behavior. Our function failed to truly mock Game class so we had to add the following code at the bottom of Game.js.

```javascript
function GameFactory() {
  return {
    build: (player = new Player()) => new Game(player)
  };
}
```

This essentially allows us to create a new instance of Game in a different way. This method  is most useful for testing, and especially necessary when the class has arguments (e.g instances of another class) that are passed to the constructor. 

Inside the factory function, in this example we've stated the build function creates a new Player instance that we've passed as an argument to new Game instance. 

Now all we need to do in our IndexSpec.js test is write the following code:

```javascript
beforeEach(() => {
    gameFactory = new GameFactory();
     spyOn(gameFactory, 'build').and.returnValue(mockGame);
    index = new Index(gameFactory, mockDocument);
...
});
```

and inside Index.js we wrote:

```javascript
function Index(gameFactory = new GameFactory(), documentObject = document) {
  const canvas = documentObject.querySelector('canvas');
..
  this.game = gameFactory.build();
..
}
```

This successfully mocked what we our game class!

Overall a productive day. 