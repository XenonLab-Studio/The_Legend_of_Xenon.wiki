## ABOUT THE GAME
-----------------

The Xenon legend is conceptually trivial: you are trapped in a complex, infinitely deep dungeon from which you say you can not escape. You're not ready to give up your life yet, are you? kill as many enemies as possible before your life ends.

As you dive deeper into the dungeon, you will encounter other fearsome enemies, while the familiar ones will increase in power. It is said that eventually the beasts of the dungeon become so powerful that they can kill even the most daring heroes with a single blow.

Will you be so brave as to descend into the abyss without end and gain eternal glory?

<br>

## GAMEPLAY INFORMATION
-----------------------

Legend of Xenon has a very simple concept: Kill as many monsters as you can and amass as much gold as you can, diving ever deeper into infinite Dungeon, until you die. There is no "victory" condition; the only objective provided by the design is "see how far you get, how much gold you gather, and how many monsters you kill".

There are no new gameplay features currently planned.

<br>

NEW FEATURES IN RELEASE 1.7
---------------------------
* The curses-based display module should do much less I/O now.
* There is now a "wizard" mode for debugging purposes. Enable it by changing
  the WIZARD_MODE macro in lox.h from 0 to 1.
* Certain monsters are now (much) easier to hit. (In particular, a first
  level character is now capable of hitting a bad elf, and it's virtually
  impossible to miss a zombie.)
* Necromantic bolts and lightning bolts now use pure-agility defence.
* Once your food counter hits the lower end cap, rings of regeneration
  cease to function.
  
<br>

BUG FIXES IN RELEASE 1.7
------------------------
* 'eating' now consumes a turn as well as an item of food.
* Wizards no longer drop runeswords.
* The HP and XP of wraiths have been corrected to be more appropriate for their
  power rating.
* The armour spoiler now correctly proclaims itself to be the armour spoiler.

<br>

## REPORTING BUGS
-----------------

Report bugs via e-mail to xenonlab.develop@gmail.com. Or open a discussion (issues) on the official github repository, clearly describing the problems you've encountered and possibly your willingness to collaborate on the project.

Thank you.

<br>

## THANKS TO
------------

* **Jeff Lait**, for the seven-day Roguelike Cuixlenge concept (e The POWDER speed system, which I have roughly implemented), and for the suggestion of armor and weapons that are slowly consumed through use and therefore the player must transport the spare parts to repair them (crafting mode).
* **Jon Amery**, for reporting a bug in v1.0 that led me to discover that I had not entered a voice to identify the scrolls while the magic clothes were not identified during use. The worldly clothes were not listed correctly in the inventory. Jon also identified a bug that I was able to solve (concerning the evoked monsters), which I have corrected now.
* **Adam White**, for warning me that I was misusing the long int size, which caused some bugs.
* **Gero Kunter**, for reporting a lot of bugs in v1.2 and v1.3 and some great tips to improve the balance of the game.
* **David Damerell**, for a series of bug reports.
* **Richard Kettlewell**, for suggestions on building the game on Darwin (MacOS).
* Programmers of open source roguelike games, which I have played and studied over the years: NetHack, Angband, Brogue, and Dungeon Crawl Stone Soup.

Finally a thank you to you, that you have downloaded this game <3

<br>