# StickPal
A friendly Pair right on your Computer
stickpal

two little stickmen live on your desktop, maca and roni. they walk around on top of your windows, climb ramps and walls, hang from ledges and lower themselves down, eat, drink, chat, fight and mess around. windows only

how to run
install python then run pip install PySide6 numpy mss
optional, pip install uiautomation so they can read text you highlight
then run python StickPal.py
numpad 7 opens the settings panel, numpad 8 shows what they see

controlling them
you can control both at the same time, turn it on under each pals tab or from the right click menu
maca uses wasd to move, space to jump, e to punch, q to pick up and throw, r to call roni or draw an object
roni uses the arrow keys to move, numpad 0 to jump, right ctrl to punch, left shift to pick up and throw, numpad dot to call maca or draw an object
tap a direction twice to run
punch while holding something to use it, so eat it or swing it or throw a bomb
down plus punch is a kick, up plus punch is a block
hold the pick up key and let go to throw, up lobs it and down throws low
hold the third key to draw the selected object, hold it and press left or right to change object
the third key plus down makes you sit next to the other one

blocking keys
there is an option in the play tab to block inputs so only the keys that steer the pals get swallowed and everything else works normaly
toggle it with numpad 3, if something else is using that it picks numpad 2 and then 1, the play tab tells you witch one it got
needs numlock on. it stops swallowing while left ctrl, alt or win is held, and while the panel is in front so you can still type in it

objects and the spark bar
there is a 4th bar called spark. eating when hunger is full or drinking when thirst is full adds 10 to it
with enough spark they can draw about 80 different objects, swords, bombs, bouncy balls, wings that let them fly for a bit and lots more
drawn objects cant be eaten
you can drag any object with the mouse, drop it on the bin in the bottom right to recycle it, or right click it to send a pal to go get it
the pals pick things up themselves and put the ones they dont need in the bin to recyle them so the screen doesnt get clogged

weather
rain, snow, thunderstorm, hail, fog, sunshine, falling leaves, sandstorm, fireflies, meteor shower, rainbow and aurora
buttons are in the general tab and the right click menu
dialogues
paste your dialogue tables at the very end of the script between the two paste dialogues lines
use the names maca and roni in them
