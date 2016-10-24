Checkpoint 2


Jiaxuan li(@Feisn):
- 3 champion images（Osiris,Wadjet,Khepri)
- 1 ability icons
- 11 ability animations.

Sanika Naik (@sanika97): 
- 1 champion (fat tank)
- 4 ability icons
- Cutscene and boss for team the_gaggle
- Attacking icon for team quackpack 

Silin Liu (@nilis640):
- TargetBerserk.java (in the package uq.deco2800.pyramidscheme.champions.abilities)
- TargetAnnihilate.java (in the package uq.deco2800.pyramidscheme.champions.abilities)
- TargetDefenseAura.java (in the package uq.deco2800.pyramidscheme.champions.abilities)
- TargetIronSkin.java (in the package uq.deco2800.pyramidscheme.champions.abilities)
- TargetTauntAttack.java (in the package uq.deco2800.pyramidscheme.champions.abilities)

Josh Fry (@jnfry):
- Redesign of champion images to include a thicker border and no background, for better integration with updated game backgrounds. Also resized a range of icons / champion images to combat the looming memory issues. See ticket #16
- Refactoring of champion creation from the old format, to the new champions.xml format: 

        src.main.resources.champions.xml

- Created a champion cache to perform a single load and storage of champions from champions.xml: 

        src.main.java.uq.deco2800.pyramidscheme.champions.ChampionCache.java

- Refactoring and redesign of champion screen and its controller to read the contents of the champion cache and dynamically add them to the screen with 5 champions per line (background done by @liamsimpson). Added a mouseover handler that adds a glow effect behind the currently hovered champion:

        src.main.java.uq.deco2800.pyramidscheme.controllers.championScreenController
        src.main.resources.resources.fxml.ChampionScreen.fxml

- Implemented DuckDust integration in abilities to better balance and limit their use (some minor collaboration with @email4nickp on improving ability integration with state machine):

        src.main.java.uq.deco2800.pyramidscheme.controllers.statemachine.AbilityNode.java
        src.main.java.uq.deco2800.pyramidscheme.controllers.BasicMatchController.java
        src.main.java.uq.deco2800.pyramidscheme.champions.abilities

- Added improved toString methods to abilities that were used for in-game tooltips and equality tests:

        src.main.java.uq.deco2800.pyramidscheme.champions.abilities

- Minor champion cache tests, as well as toString, getImagePath, and activateAbility tests for close to all abilities:

        src.test.java.uq.deco2800.pyramidscheme.champions.AbilityTest.java
        src.test.java.uq.deco2800.pyramidscheme.champions.ChampionCacheTest.java

- Collaboration with @liamsimpson from team rocket to implement the appearance of a selected avatar in chat. Also added a game-wide listener for `TAB`, that checks if you're logged in, makes chat appear if you are, no matter what screen you were on.

        src.main.java.uq.deco2800.pyramidscheme.controllers.ChatRoomController: onChannelSelected(ChatChannel) method for avatar changing
        src.main.java.uq.deco2800.pyramidscheme.game.GameManager: chatRoomListener implementation

- Added easter egg / useful dev tool to be known as `thereisnospoon` to the `basicMatchController` (implements @hugokawamata's `DuckDustPool.avatarState() method`. Typing `thereisnospoon` whilst in a match against AI will set your DuckDust cap to 100 , and refresh any dust you have used.

        src.main.java.uq.deco2800.pyramidscheme.controllers.BasicMatchController

- Re-writing of wiki pages / documentation to suit the new method of creating champions and abilities. Collaborated with @lyndonmoore on the champion section of the game guide and updating the champion roster wiki page.

        https://github.com/UQdeco2800/deco2800-2016-pyramidscheme/wiki/Champions
        https://github.com/UQdeco2800/deco2800-2016-pyramidscheme/wiki/Abilities
        https://github.com/UQdeco2800/deco2800-2016-pyramidscheme/wiki/Game-Guide#section-six-champions-lyndonmoore-jnfry
        https://github.com/UQdeco2800/deco2800-2016-pyramidscheme/wiki/Champion-Roster
        
- A range of sonar bug, vulnerability, and code smell fixes.

- Opened ticket `https://github.com/UQdeco2800/deco2800-2016-pyramidscheme/issues/65` as a way for designers to post their mockups so that the game looks like a single unit, and not fragmented with a range of different styles.