April 11th: 
Created a game object within the pipe asset, creating an invisible game object between the bottom pipe and top pipe to allow space between the pipes to recognize the collision and enable a behaviour. Enabled behaviour by first referencing the game object of Middle Pipe to the Logic Manager by using tags and using the name of the tag, to reference the Logic script(which adds points to the UI Score) and using the Middle Pipe game object to increase the score when coming into contact with the Bird game object. By refering the public function of the score to be referenced in the Middle Pipe script.
Now, whenever the bird clears the space between the pipes, the score adds up by one.

Under Canvas, created an empty object and renamed it to "Game Over Screen".
Under the parent of the game object of the Game Over Screen, added UI>Legacy>Text, then added literal text that says, "Game Over!".
Centered the text, made the font size 95, with a red text to exaggerate the game over scene. 
Under the Game Over Screen object, added a UI>Legacy>Button. Resized the button and repositioned it centered under the "Game Over!" Text. And under the Button, I replaced the text with, "Play Again."

Added onto the Logic Script with a new public function that restarts the game. I added Scene Manager so that when the button is clicked for "Play Again!", the scene resets the whole game. But to actually apply the function, from Unity, we add under the Buttons>When Clicked to set up functions. Dragged the Logic Manager Game Object to the button and designated the function to restart the game.

To continue from there, I've established a game over screen that allows you to replay the game from the beginning after clicking the "Try again" button. Now adding onto the Logic Script, now applying a behaviour that sets the screen to be active when a condition is met. By referencing the Birb game object, referencing the logic script to initiate the screen pop up after the bird hits the pipe.