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

        `resources.champions.xml`

- Created a champion cache to perform a single load and storage of champions from champions.xml: 

        `uq.deco2800.pyramidscheme.champions.ChampionCache.java`

- Refactoring and redesign of champion screen and its controller to read the contents of the champion cache and dynamically add them to the screen with 5 champions per line (background done by @liamsimpson):

        `uq.deco2800.pyramidscheme.controllers.championScreenController
        resources.fxml.ChampionScreen.fxml`

- Implemented DuckDust integration in abilities to better balance and limit their use. Also added improved toString methods to abilities that were used for in-game tooltips:

        `uq.deco2800.pyramidscheme.controllers.statemachine.AbilityNode.java
        uq.deco2800.pyramidscheme.controllers.BasicMatchController.java
        uq.deco2800.pyramidscheme.champions.abilities`