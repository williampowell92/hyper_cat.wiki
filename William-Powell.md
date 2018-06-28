# Tuesday 26th June

### Testing keyboard input

Today we hit our first blocker, unit testing our 'Keyboarder' class. The Keyboarder class is responsible for recording keyboard input from the user for the game to use. We knew how to catch a keyboard input event in our code:

```javascript
window.onkeydown = function onKeyDown(e) {
  <do this>
};

window.onkeyup = function onKeyUp(e) {
  <do this>
};
``` 

Our challenge was to create fake keyboard presses to make sure our class was doing the right thing. After some intensive Googling, and lots of trial and error, we found the code we were looking for:

```javascript
function pressKey(key) {
  const event = new KeyboardEvent('keydown', { key });
  window.dispatchEvent(event);
}

function releaseKey(key) {
  const event = new KeyboardEvent('keyup', { key });
  window.dispatchEvent(event);
}
```

These functions create keyboard events, with the key specified saved into them, and dispatches them in the window. We could then call these events at will and test that our Keyboarder class was recording key presses correctly.