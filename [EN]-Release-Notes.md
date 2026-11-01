# Release Notes

## Version 1.65

New features:
- Introduced "Achievements" (32 so far)

Miscellaneous:
- Improvements to the build process (thanks to grimreaper)
- Code cleanup
- SDK target version 37

## Version 1.64

New features:
- The “buy multiple upgrades” button is available for all types of chips (issue #262)


Bug fixes:
- Hero requirements corrected to make Sid Meier available again (fixes issue #267)
- SHR and SHL had limited effect above a certain chip strength (fixes issue #265)
- ACC chips are redrawn after end of cooldown (fixes issue #264)

Miscellaneous:
- Swapped positions of the SELL and the multi-buy buttons for chip upgrades (fixes issue #263)
- Moved the “scroll lock” button to the top of the screen
- The 7 segment display now has a profiled outline, making it look slightly better.



## Version 1.63

New features:
- added buttons to buy several SUB or SHR chips at once
- on the welcome screen, added a small LED block indicating the series

Bug fixes:
- corrected the avialbility constraint for Margaret Hamilton
- corrected the layout for the "Reset all heroes?" dialogue
- fixed another small bug in the memory bank view

Miscellaneous:
- New hero colour for Sid Meier. Also changed some of the hero availability conditions (see game wiki)

## Version 1.62

New features:
- New heroine for the ENDLESS series: Karen Spärck Jones. This hero increases the number of attackers using the same path, and thus make it easier to deal with them.

Bug fixes:
- fixed a game crash on systems running Android version lowers than 15 (issue #354)

Miscellaneous:
- Translations updated.

## Version 1.61

New features:
- A faint line simulates a "burnt in" image  in the terminal display.

Bug fixes:
- Layout errors fixed.
- In the memory bank view, the topmost line could extend beyond the rectangle.
- Hero stage restrictions no longer apply to turbo series. Fixes issue #252.

Miscellaneous:
- Translations updated.

## Version 1.60 

New features:
- The Zoom in / Zoom out buttons can be disabled in the Settings dialogue.
- The “About” dialogue has been replaced by a new “Extras” activity that can be swiped left and right and provides more space for additional elements.
- A seven-segment display clock has been added to the Extras activity.
- A “memory bank” visualization has been added to visualize the infomation gained in the game. This is just cosmetic, there is no game funtionality for this. NB: Info gained is registered only from version 1.59 onwards.
- The Release Notes section has been removed. Instead, the browser app is called to show the release notes on the web.
- The seven-segment display now has a decimal point.
- Chinese translation added (thanks to lalala_233)

Bug fixes:
- Scrolling has been made less smooth but more responsive.
- Fixed a bug that made the CPU image disappear after losing a life

Miscellaneous:
- The obsolete legacy save file "prefs.xml.xml" is permanently deleted.


## Version 1.59

New features:
- The view is now scaled using buttons rather than the two-finger pinch gesture.
- The level selection scrolls automatically to the end of the list.

Bug fixes:
- Further adjustments for ‘Edge-to-Edge’ mode
- Fixed Issue #249 (hopefully)
- When importing save files, the message regarding different version statuses was unclear.


## Version 1.58

New features:
- Game can be exported and restored in the “settings” dialogue
- Game view can handle "edge-to-edge" (full screen) mode

Bug fixes:
- Fixed a problem with scrolling (issue #247)
- Corrected display of MEM chips with several internal registers (issue #233)
- Placing additional chips could result in an endless loop when creating a stage

Miscellaneous:
- Minimal SDK level changed from 21 to 23 (corresponding to Android 6)
- Inclusion of newer versions of some system libs.


## Version 1.57

New features:
- None.

Bug fixes:
- Disabled code optimization in order to avoid the app crashing

Miscellaneous:
- Use of target SDK 36



## Version 1.56

New features:
- The game view can be scaled using the "pinch" gesture.

Bug fixes:
- Corrected available chip types and number of waves for stages 22 and 32
- Made the outline around active MEM chips more recognizable (issue #233).
- Graphical stage layout tended to be rather elongated on large devices.

Miscellaneous:
- Heroes to go on holiday must be re-selected each time a leave level is entered (issue #210).



## Version 1.55

New features:
- Italian translation added

Bug fixes:
none

Miscellaneous:
- build environment updated, API modernisations



## Version 1.54

New features:
- Explanatory text added to level 98. Fixes issue #214.

Bug fixes:
- Selling chips created by von Neumann could yield absurdly high amounts of information. These chips now sell only for 8 bits max. Fixes issue #211.
- Chips created by von Neumann are now limited to level 10. Fixes issue #207.



## Version 1.53

New Features:
- Added a “really fast forward” button (must be enabled in the settings)

Bug fixes:
- level number was not shown in hex when failing a level

Miscellaneous:
- Made “fast forward” mode slightly slower
- New "did you know" entry



## Version 1.52

New Features:
- Stage numbers are optionally shown in hex (must be activated in Settings)

Bug fixes:
- When leaving the hero screen, the current hero is de-selected. Fixes issue #206.
- Coins in the hero screen are no longer shown separately if there are too many of them. Fixes issue #208.
- If an attacker becomes released from ACC or MEM during its fade-out animation, it no longer disappears. Fixes issue #212.



## Version 1.51

New features:
- When playing the first time in "endless", 4 coins are granted for free to help get things going.

Bug fixes:
- If a stage in "endless" mode cannot be loaded, a new stage layout is generated.
- Chips created by von Neumann with level 2 or higher now have the correct value. When selling these chips, the refund is halved.
- Heroes that are active are always visible now, even if their prerequisites are no longer met.
- The number of available coins were not saved if a stage was not finished.
- Chips with level < 1 are removed at the beginning of a stage.

Miscellaneous:
- The additional chips created by the game (both helpful and unwanted) are recreated every time the level is played.
- Turing's biography now mentions that the Enigma was initially broken by the Polish Cipher Bureau.



## Version 1.50

New features:
- Link to Wikipedia articles added for heroes and heroines

Bug fixes:
- Fixed a bug when changing between apps in the hero screen



## Version 1.49

New features:
- New hero: John von Neumann
- Some more "did you know" text

Bug fixes:
- Attackers stored in MEM or ACC sometimes remained visible on the screen.
- The text on the chips is scaled down if it doesn't fit into the rectangle.

Miscellaneous:
- Small changes in the hero dependency tree. For the current tree, see the game's wiki.
- Ameliorations to the "Level Select" and the "Info" screen
- Reduced cost of resistor chips


## Version 1.48

Bug fixes:
- No reward coins were awarded in Endless series after a game reset.

Miscellaneous:
- Heros are no longer automatically available in TURBO and ENDLESS. The "hero tree" applies for all series.



## Version 1.47

New features:
- "Endless" series can be reset independently of the basic series.

Bug fixes:
- Background image no longer changes when switching between apps.
- Attackers held in MEM chips kept this state even after being released.



## Version 1.46

New features:
- added a special Christmas level
- The game's language can be changed via the device Settings dialogue.

Bug fixes:
- added a safety catch for "trapped" attackers
- corrected a migration problem


## Version 1.45

New features:
- The "mission briefing" text is now scrollable. This should avoid the text overlapping if it doesn't fit on the screen.

Bug fixes:
- Corrected portrait image for John Conway



## Version 1.44

New features:
- New hero: John Conway
- Some more "Did you know" texts.

Bug fixes:
- Some fixes to the "purchase lives" dialogue

Miscellaneous:
- Major re-organisation of save files. This should result in faster loading, and generally
  less laggy behaviour of the app.



## Version 1.43

New features:
- In “endless” mode, lost lives can be recovered for coins by tapping on the CPU.

Bug fixes:
- Some text size and other layout corrections
- The “quit level” dialogue now freezes the game.


## Version 1.42

New features:
- Stage number is displayed on the game screen

Bug fixes:
- Fixed some problems when selecting heroes for leave
- Fixed "heat to cash" conversion calculation for resistors

Miscellaneous:
- The required "shortest path length" in endless mode has been raised for stage numbers > 200


## Version 1.41

Bug fixes:
- Fixed some problems when returning after switching apps
- Better loading and scaling of background images
- Margaret Hamilton must not appear before stage 24.
- Some text corrections

Miscellaneous:
- Massively reduced the number of waves for higher stages in Endless mode
- Resistors now act simultaneously on all targets in range.
- Slightly changed the screen size of several game elements


## Version 1.40

New features:
- New heroes: Claude Shannon, George Boole, Whit Diffie
- Resistors now produce heat, which can be converted into information if Shannon is available.
- Some more "Did you know" messages.

Bug fixes:
- Avoid a situation where the player must choose a hero, but none is displayed.
- Heroes always went off for three levels, regardless of what the text said.
- The game uses a default system font if the desired font is not available. This had led to crashes on some devices.


## Version 1.39

New features:
- Starting with "endless" stage 16, heroes may go on holiday. The player must choose one of several proposed heroes and grant leave to one of them.

Bug fixes:
- Attackers that were slowed down by resistors behaved weird in ACC and MEM chips.

Miscellaneous:
- The slowing effect of resistors now depend on the attacker's value. The stronger the attacker, the more it gets slowed.





## Version 1.38

New features:
- The attackers held in the internal register of MEM and ACC are now released when selling the chip.

Bug fixes:
- Game elements as well as hired heroes became active only when the stage was played a second time.
- MEM and ACC chips are no longer "emptied" when resuming the app.

Miscellaneous:
- Removed the SELL option in stage 6




## Version 1.37

Bug fixes:
- Fixed some bugs that occurred when re-entering the application.

Miscellaneous:
- Use of a custom font for chips and code fragments.



## Version 1.36

New functions:
- New chip type: Resistors
- Level 32 added
- New heroes: Georg Ohm, Alessandro Volta

Bug fixes:
- The level indicator on the welcome screen was limited to 99.


## Version 1.35

Bug fixes:
- Fixed an occasional game crash when there were lots of attackers.
- Leibniz is no longer affected by Sid Meier.
- MEM chips are no longer sold instantly.


## Version 1.34

IMPORTANT: The "Endless" level series now has its own CryptoCoins and a separate set of heroes. The existing coins have been distributed proportionally. Under certain circumstances, the heroes had to be reset; in this case, the coins have been credited to you and you will have to hire the heroes again.
The difficulty of the Endless levels has been drastically reduced in compensation.

New functions:
- New hero: Gottfried Wilhelm Leibniz.

Bug fixes:
- There were no CryptoCoins for level 30.
- ACC chips showed more than one slot, although they can only hold one value.

Miscellaneous:
- Tramiel is limited to level 5 now.
- Upgrade of MEM chips is significantly more expensive and requires Leibniz.

## Version 1.33

New Features:
-    Two more levels were added, introducing SPLT and DUP.
-    Heros now can be downgraded individually.
-    MEM chips can be upgraded (up to level 4) to hold more than one value. An explanatory text was added to stage 14.

Miscellaneous:
-    Chips now target cryptocoins first


## Version 1.32

New Features:
-    New hero added: Margaret Hamilton

Bugfixes:
-    Level selection in "endless" series was limited.
-    Two MEM chips could swallow the same attacker simultaneously.


## Version 1.31

New Features:
-    Two more types of "negative" chips: DUP and SPLT
    (an introductory level with explanation will be added later).

Bugfixes:
-    Number of negative chips in "endless" stages reduced.
-    Revised the calculation of stage difficulty in endless stages.
-    Isolated slots are avoided, paths have a minimum length.

Miscellaneous:
-    Removal cost of negative chips depend on how many have already been removed.


## Version 1.30

New Features:
-    new hero: Claude Chappe
-    Clearer design for buying and selling chips
-    Chips now choose their target intelligently (with more than one attacker in range)
-    Added an easter egg

Bugfixes:
-    No new "endless" stages were available in the level selector beyond level 28.
-    Heat generation and damage corrected and adjusted
-    Fixed yet another bug when resuming the game

Miscellaneous:
-    Changes in "endless" stage generation. Difficulty of the stage layout increases with the level. Impossible configurations are avoided.
-    Changed the order of some levels in "normal" mode to make the difficulty progress more consistently.


## Version 1.29

New Features:
- New design for welcome screen. Moved "start new game" to "settings". Added Release Notes in "info" section.
- Revised generation of levels in "endless" series and made these levels clearer. Multiple CPUs are now possible.

Bugfixes:
- Attackers were accelerated too much in ACC chips
- Correction of speed control button size
- Scrolling hero list was too slow

Miscellaneous:
- IMPORTANT: MEM chips must now be cleared "by hand" before they can absorb next attackers.



## Version 1.28

New Features:
- New "endless" level series
- In the "About" screen, added links for accessing the game wiki and the license on the Internet.
- Chips are not removed instantly after being sold. Instead, they complete their current cooldown.

Bugfixes:
- The game crashed when trying to display kiB values

Miscellaneous:
- decreased overall attacker frequency
- slightly increased Mandelbrot's effect
- Attackers now have their speed slightly altered by ACC chips
- several adjustments to game play



## Version 1.27

New Features:
- Chips can be bought and sold even when game is paused.
- Introduction of "heat". Overheating may result in loss of one life.
- Temperature sensor added to score board.
- New chip type: NOP
- New hero: Jack Kilby

Bugfixes:
- Passing coins do no longer activate MEM chips.
- Chip type is shown on description of range-extending heroes.
- Text on "Hire" button did not change on purchase or reset.
- Score board layout improved.

Miscellaneous:
- Re-organization of preferences / saved games file
- Changed the way how "game speed" is handled


## Version 1.26

New Features:
- new "settings" and "about" dialog
- hero biography is now scrollable
- added button to lock scrolling of the game viewport

Bugfixes:
- fixed a bug that led to loss of heroes in version 1.25.
  Added correction code to refund coins lost due to this bug.
- chip sell prices were not converted to B or kiB
- SHR 9 (and higher) chips had no effect
- attackers stopped appearing when pausing the game between two waves
- corrected delay between waves in "fast forward" mode

Miscellaneous:
- stage 8 made easier
- LEDs now go out instead of turning red


## Version 1.25

Version withdrawn due to a serious bug.


## Version 1.24

New Features:
- new background pictures
- hero costs are shown on the 'hire' button
- overall small graphical improvements

Bugfixes:
- game stays in portrait mode, keeps the device awake
- corrected coin count and size of attackers when resuming game

Miscellaneous:
- replaced Android system style dialogs by custom design


## Version 1.23

Version skipped, not published.


## Version 1.22

New Features:
- hero added: Sid Meier
- new chip type: CLK
- two more levels: 27, 28
- new setting 'use large game elements'

Bugfixes:
- during the stage intermezzo, the game state was not restored correctly
- tapping area of attackers was too small on high-res screens

Miscellaneous:
- changes in the hero 'tech tree'
- changed appearance of speed control buttons


## Version 1.21

New Features:
- game runs more smoothly

Bugfixes:
- effect of H. W. Franke was incorrect in fast-forward mode



## Version 1.20

New Features:
- new heroine: Grace Hopper
- added "return/replay" button
- switch in settings for large buttons
- hero upgrade details show up when long-tapping the hero card

Bugfixes:
- level selector always started on "normal"
- 

Miscellaneous:
- made stage 22 and 24 easier
- changed strength of heroes' strengths and upgrade costs


## Version 1.19

New Features:
- graphical improvements throughout the game
- new welcome screen design
- heroes added: Bruce Schneier, Benoit B. Mandelbrot

Bugfixes:
- fixed several bug when resuming game (unfortunately, not all of them)
- 'turbo' level was still available after restarting the game

Miscellaneous:
- cleanup of hero "tech tree"


## Version 1.18

Bugfixes:
- Coins were not refunded when resetting heroes

Miscellaneous:
- 'Heroes' button is visible also when there are no coins to spent





## Version 1.17

- Added 'turbo' mode for replaying levels with increased difficulty.
- Added level 26.
- Added two more heroes (Norbert Wiener, Blaise Pascal).
- Added 'retry' button after lost levels.



## Version 1.16

- Performance improvements
- Hero cards and coin symbols now scale with screen resolution
- French translation extended
- fixed incorrect count of coins on level selection screen
- minor bug fixes



## Version 1.15

Bugfixes:
- size of text and game elements scales with screen resolution,
making the game look better on devices with large displays.

Miscellaneous:
- increased effect of H. W. Franke


## Version 1.14

New features:
- added level 24 and 25
- new chip types: SHL and ADD

Bugfixes:
- cryptocoins are no longer affected by ACC and MEM chips
- the "settings" button had no effect

Miscellaneous:
- "loading" notification added
- ACC chips get more expensive when there are already chips of the same type
- German translation added



## Version 1.13

New features:
- added level 22 and 23
- On the welcome screen, the RESUME button now shows the next level to be played.

Bugfixes:
- the game no longer crashes when trying to resume a game beyond the last level
- fixed a bug that let attackers always appear as binary and never as hex
- MEM chips can now be sold

Miscellaneous:
- darkened some background images that were too distracting
- tapping on the CPU no longer pauses the game. (This was annoying on cluttered maps.)


## Version 1.12

published to F-Droid

