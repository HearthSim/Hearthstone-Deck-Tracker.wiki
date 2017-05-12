### General
* [Is Blizzard okay with this?](#blizzard)
* [I've extracted the program's zip file, where is the exe?](#no-exe)
* [HDT is not starting / crashing at start up. How do I fix this?](#not-starting)
* [Why is my game so choppy / FPS so low after using HDT?](#performance)
* [Is HDT available for macOS?](#macos)
* [I can't find the shortcut after installation.](#shortcut)
* [Problems caused by other programs in combination with HDT](#other-programs)

### Decks
* [What is the difference between an Active and Selected deck?](#active-deck)
* [Decks I create are not showing up or disappear when I apply a tag.](#tag-filter)
* [Exporting is not working properly / missing cards.](#exporting)

### Stats
* [How can I add games manually?](#add-game)
* [Why are my games and/or stats not being displayed/saved?](#games-stats)
* [I'm getting no stats displayed on the deck list screen, even though I have games recorded.](#no-stats)
* [How can I reset my stats?](#reset-stats)

### Overlay
* [Overlay not visible / hidden behind Hearthstone](#overlay-hidden)
* [It's not detecting cards I or my opponent play.](#not-working)
* [The overlay is only showing the cards that have been played, what about those left in my deck?](#only-drawn)
* [How is the probability for my opponent holding a card calculated?](#holdingprobability)


***
#### <a name="blizzard"></a>Is Blizzard okay with this?
- [any app that duplicates what you can do with a pencil and paper already is fine.](https://twitter.com/bdbrode/status/511151446038179840) -Ben Brode
- [It's not against the TOS [...]](https://twitter.com/CM_Zeriyah/status/589171381381672960) -Zeriyah

#### <a name="not-starting"></a>HDT is not starting / crashing at start up. How do I fix this?
- Do you have Windows Vista or higher and .NET Framework 4.5 or higher?
- Have you extracted all the files? Don't start HDT from a zipped folder.
- Try reinstalling / repairing your .NET Framework installation
- Is there a log entry in the windows event viewer (Windows start menu > control panel > management tool > event viewer > windows log > application)

#### <a name="other-programs"></a>Problems caused by other programs in combination with HDT
- Crashes
  - RadeonPro (see [here](https://github.com/HearthSim/Hearthstone-Deck-Tracker/issues/2932))
  - Raptr / AMD Gaming Evolved (see [here](https://github.com/HearthSim/Hearthstone-Deck-Tracker/issues/2822))

#### <a name="no-exe"></a>I've extracted the program's zip file, where is the exe?
- You have probably downloaded the program source code accidentally. Get the [latest release here](https://hsdecktracker.net/download/) (or get the [old, portable installer here](https://github.com/HearthSim/Hearthstone-Deck-Tracker/releases/latest)).
- If this doesn't solve the problem, your anti-virus software has likely deleted the Hearthstone Deck Tracker exe file for some reason. Check your anti-virus settings. 

#### <a name="only-drawn"></a>The overlay is only showing the cards that have been played, what about those left in my deck?
- You need to have an *Active* deck for the overlay to show you the cards remaining, see [What is the difference between an Active and Selected deck?](#active-deck) for more.

#### <a name="active-deck"></a>What is the difference between an Active and Selected deck?
- Since version 0.10.5 the method of picking a deck has changed.
- There is a now a difference between an *Active* deck and a *Selected* deck.
- The *Active* deck is the one you want to play with in a game.
- A *Selected* deck allows you to view the deck without interfering with the deck that you are playing with.
- To make a deck active you click **USE** to the right of the deck name.

 ![Decks - Use](http://i.imgur.com/SfgF1Xh.png)
- It then displays as **ACTIVE**

 ![Decks - Active](http://i.imgur.com/JIhRIYV.png)
- Clicking elsewhere on a deck makes it *Selected*, it is highlighted with the current theme color.

 ![Decks - Select](http://i.imgur.com/1OXgKWd.png)

***
#### <a name="games-stats"></a>Games and/or Stats are not being saved
- First, make sure you have an [Active deck](#active-deck), otherwise games will not be associated with any deck.
- Next, open the options and go to the *Stats* section

 ![Options - Stats](http://i.imgur.com/LjX6It1.png)
- Make sure the *RECORD FOR* section has the game modes checked that you want recorded (e.g. Ranked, Arena).
- Also, ensure the *DISPLAY* settings are what you want - these will govern the win/loss stats that appear on the deck list and on the in game overlay.
- If the stats seem to be missing from the `STATS > GAMES & STATISTICS` window, check that the filters are not restricting the games that you are interested in.

***
#### <a name="add-game"></a>How can I add games manually?
- Constructed
    - Set the deck you want to add a game to as active
    - Go to `STATS > CONSTRUCTED`
    - Select `Matches`
    - Then click on *ADD NEW GAME TO ACTIVE DECK*
- Arena
    - Go to `STATS > ARENA`
    - Select `Runs & matches`
    - Select the run you want to add a game to
    - Then click on *ADD GAME*

***
### <a name="reset-stats"></a>How can I reset my stats?
- Exit HDT
- Go to `%AppData%\HearthstoneDeckTracker` and delete `DeckStats.xml` and `DefaultDeckStats.xml`

***
#### <a name="tag-filter"></a>Decks I create are not showing up or disappear when I apply a tag.
- Make sure you are not filtering out the missing decks.

 ![Filters](http://i.imgur.com/9zLFFfF.png)

***
#### <a name="no-stats"></a>I'm getting no stats displayed on the deck list screen, even though I have games recorded.
- Go to `Options > Tracker > Stats` and check the settings in the *Display* group
- Make sure you are not filtering out stats, for example if *Mode* is set to *Ranked* all Arena decks show *No Stats*.

 ![Imgur](http://i.imgur.com/dtkVP1R.png)

***
#### <a name="performance"></a>Why is my game so choppy / FPS so low after using HDT?
- Scenario 1: Performance problems only occour while HDT is running:
  - Enable Windows Aero.
- Scenario 2: Performance problems occour even if HDT is not running:
  - HDT enables Hearthstones debug-logging "feature" (required to obtain any and all information)
  - *A lot* is written to that log, apparently resultung in performance issues in some cases.
  - **A possible solution** seems to be to set `%USERPROFILE%\AppData\Local\Blizzard` as an exception in Windows Defender. ([source](https://www.reddit.com/r/hearthstone/comments/3hjxg0/does_anyone_experience_problems_with_windows_10/cuafv6n?context=3))
  - If the previous one is not working there is no way around it, if you want to use HDT. The logging was not intended to be used in this way, so there will most likely never be a fix for it.
  - So the only "fix" your FPS issues (you will no longer be able to use HDT): Close Hearthstone and HDT, then run the "HDTUninstaller.exe" found in the same folder. Click `Hearthstone Logging: REMOVE`. After restarting, your game should be back to normal, but running HDT again will re-enable the logging. 

***
#### <a name="overlay-hidden"></a>Overlay not visible / hidden behind Hearthstone.
- Try running HDT as admin.
- If running as admin doesn't work immediately, rebooting seems to help sometimes.
- For more information see https://github.com/HearthSim/Hearthstone-Deck-Tracker/issues/3143

***
#### <a name="not-working"></a>It's not detecting cards I or my opponent play.
To fix this try the following:
- Restart Hearthstone.
- If the problem persists: See **[here](https://github.com/Epix37/Hearthstone-Deck-Tracker/wiki/Setting-up-the-log.config)** on how to manually set up the log.config.
- Problem still persists: Make sure the Hearthstone path is set correctly. `options > tracker > settings > set hearthstone path` (There were user reports of this not working, to manually do this: Close HDT, go to `%AppData%/HearthstoneDeckTracker` (Win+R, paste), open the `config.xml` with any texteditor and look for `<HearthstoneDirectory>...</HearthstoneDirectory>`. Set this to the correct path.
  - The correct path is the one used in the Battle.net app options (`Battle.net icon > Settings > Game Install/Update > Game Installation > Hearthstone`)
- Check if the log files are created at `<HearthstoneDir>\Logs` and written to. If there aren't any logs or if the logs are outdated:
  - Unblock Hearthstone in your antivirus programs
  - Exit Hearthstone, delete `%LOCALAPPDATA%\Blizzard\Hearthstone`, start HDT and then start Hearthstone again
- If you are using the same Hearthstone installation since beta, try reinstalling Hearthstone ([see here](https://github.com/HearthSim/Hearthstone-Deck-Tracker/issues/2594))

***
#### <a name="exporting"></a>Exporting is not working properly / missing cards.
* If __about half the cards are missing__ every time:
  * This is a windows 8 (and above?) touchscreen issue, where the search box jumps around:
  * ![searchbox](https://cloud.githubusercontent.com/assets/8322638/4337749/6776e8a6-4012-11e4-9219-a66306ca85cf.jpg)
  * To fix this: Find hearthstone.exe in C:\Program Files (x86), right click, and select Properties. Then go to the Compatibility tab. Check the box for "Run this program in compatability mode for" and select Windows 7. Then restart Hearthstone.
* If the __first few cards are missing__ most of the time or it gets stuck on the 0-mana filter:
  * Go to `options > tracker > exporting` (enable `advanced options` at the bottom) and set `Wait 0 seconds before starting` to at least `1`.
  * In addition to that you may want to try lowering the speed.
* If __a few random cards are missing__ most of the time:
  * Go to `options > tracker > exporting` (enable `advanced options` at the bottom) and lower the speed setting.
* If it just keeps clicking "Deck Helper" check the in-game settings and make sure a resolution is selected.
* If none of those apply/help:
  * Make sure a explicit resolution is set in Hearthstone.
  * Try running HDT as administrator.
  * Try restarting Hearthstone.

***
#### <a name="holdingprobability"></a>How is the probability for my opponent holding a card calculated?
[See here](https://github.com/Epix37/Hearthstone-Deck-Tracker/issues/1697#issuecomment-153879995).

***
#### <a name="macos"></a>Is HDT available for macOS?
There are currently no plans for an macOS version. Check out [HSTracker](https://github.com/bmichotte/HSTracker) by [@bmichotte](https://github.com/bmichotte).

***
#### <a name="shortcut"></a>I can't find the shortcut after installation.
Some computers have a problem creating the shortcut, this is an issue with the installer library [Squirrel/Squirrel.Windows#509](https://github.com/Squirrel/Squirrel.Windows/issues/509).

You will need to create your own shortcut with the following target (replace *&lt;User&gt;* with your windows username):
```
C:\Users\<User>\AppData\Local\HearthstoneDeckTracker\Update.exe --processStart "HearthstoneDeckTracker.exe"
```

Alternatively, press `WINDOWS + R` and enter:
```
C:\Users\<User>\AppData\Local\HearthstoneDeckTracker\Update.exe --createShortcut="HearthstoneDeckTracker.exe" --shortcut-locations="Desktop"
```