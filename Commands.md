# The Command List

The command list is your primary method of defining how your VN will actually play out. There are 5 possible commands right now, with more to be added. These are: 'SAY', 'WAIT', 'MOVE', 'SHOW' and 'SPRITE'.

# Using the Command List Interface

To add a new command, select the type of command from the dropdown menu, then click the '+' button. Note that if you have a command highlighted, adding will be done right below the highlighted command. Otherwise, it will be done at the very end of the list. 

To remove a command, click on the command you wish to remove so that it is highlighted, then click the '-' button. Commands will automatically shift up from there.

If you want to reorder commands, you can use the '↑' and '↓' buttons. They will rearrange the highlighted command by moving it up or down the order. 

![Command list detailed explanation]()

# The SAY Command

The SAY command is undoubtedly the one you'll be using the most. As its name hints, it's used when you want a character to speak. 

## Choosing a character

First, you have to choose which character will be saying the line from the dropdown. This is automatically filled from the [Character List](), so you don't need to worry about any misspellings. There are two types of character: the narrator, which is built-in, and your own.

Choosing the narrator will display the message within the narrator text box (the screen-sized one). Choosing one of your own characters will display the message within the smaller, character text box.

## Story Text

The 'Story Text' field then allows you to write out what your character will say. There are a number of HTML-like tags supported, which you can find explained in detail [here](http://digitalnativestudios.com/textmeshpro/docs/rich-text/). Additionally, you can use three UNovels tags to further customise your experience.

* <wait=*number of seconds*> (example: <wait=2>) - Pauses the display of text for *number of seconds* seconds. <wait=2> means that the next part of the text will only be displayed after 2 seconds. You can use this for long breaks after sentences. For breaks between the messages, the WAIT command is better.
* <speed=*characters/second*> (example: <speed=50>) - Increases the speed at which the message is displayed. The default is 20 characters/second.
  * If you don't close this tag, this will be the speed for the entirety of the message. The closing tag is </speed>. (example: <speed=100> WHERE WERE YOU?! </speed>)
* <punch [strength=*punch strength*] [time=*punch time*]> - 'Punches' the screen (shakes the camera). There are many ways you can use this command:
  * <punch> - punches the screen with default parameters (strength=0.7, time=0.5).
  * <punch time=1> - punches the screen with default strength for 1 second.
  * <punch strength=1> - punches the screen with strength 1 for 0.5 seconds.
  * <punch strength=1 time=1> - punches the screen with strength 1 for 1 second.

For all these tags, it's important that you write them as specified here. The commands will not work if there's a space before or after the '=' sign.

## Extras

If your character is the narrator, you will see a box called 'Refresh text box?' at the bottom. Ticking it clears the text box for the next narrator message. Leaving it unticked writes the next narrator message as a new paragraph, appended to the previous ones.

If your character is user-defined, that box becomes 'Auto-scroll text box?'. By default, if a message can't fit inside a text box, the text box will 'scroll down' to display it. This requires user input; auto-scrolling removes this requirement. You can use this, for example, if a character is freaking out and you'd want to have their fast speech to not be paused by an input check.

By default, text boxes also stay on screen after a message runs through. The only exception to that is that if a narrator speaks after a character, the character's text box will be hidden and vice-versa. Ticking the 'Hide text box?' hides the text box as soon as the message runs through. Furthermore, you can then specify how the box will be hidden, much like you can do with the scene transitions.

# The WAIT Command

The WAIT command is the simplest of them all. It inserts a pause in the execution of commands that lasts for as many seconds as you specify.

# The MOVE Command

Often times you might want to move a character sprite from its screen position to make room for other character sprites. To do that, you can use the MOvE command. Inside, you need to specify which character's sprite you want to move, its new position and over how many seconds you want the move to happen (basically, how fast you want it to be.)

The 'Hide text box?' is a duplicate of the SAY command. It allows you to specify whether you want to hide the character text box before a move. 

# The SHOW Command

The SHOW command is your primary method of showing objects on screen. 

Inside a SHOW command, you must specify what character you want to show, what emotion they should be displaying (this is chosen from the ones you defined for that character) and where on the screen you want them to appear. Additionally, you can specify how you want the image to show up, once more, similar to the scene transition.

The 'Hide?' box allows you to use the same command in reverse. You can choose which character on the screen you want to remove and in what manner.

As a note, don't worry if you choose a character that's already on the screen. You won't be able to show it twice, so the command will be ignored. The same goes for hiding a character that's not on the screen.

## Expanding the SHOW Command

Whilst the SHOW command implies that it can only be used for characters, you shouldn't let that limit you. A character is nothing but a collection of sprites – emotions – which are often used or reused, so a character can be anything. If you wish to display an image of a water bottle, or a toboggan or a pigeon, you can define a character for it and no one can stop you. 😄 

# The SPRITE Command

Often times, you may want to change a character's sprite without having to remove them from the screen and show them again. This can be achieved with the SPRITE command. Simply choose a character and the new emotion you want them to display and they'll display it.





