##### [How to use doors](#how-to-use-doors)
##### [How to add scene transition (fade in/out) to a scene](#transition)
##### [How to use HUD](#hud)
##### [How to use Save Points](#save-points)
##### [How to use items](#items)
##### [How to use Dialogue](#dialogue)

## How to use doors

1. Copy a prefab from `Assets\Tino\Doors\Prefabs` into the scene.
   - Position the door wherever you want.
1. Copy the prefab `Assets\Tino\Transition\Prefabs\Transition` into the scene.
   - This causes the scene to fade in when loaded.
1. Expand the `Transition` prefab from Step 2 that's now in the scene.
1. Drag the `Black` child to the `Black` field of the `Door` script that's inside the door you copied in Step 1.
1. Drag the `Black` child to the `Animator` field of the `Door` script that's inside the door you copied in Step 1.
   - This causes the door to fade out when used.
1. Open `Assets\Tino\Player\Scripts\WorldState.cs` in your text editor.
1. In the WorldState static object, add an element to the `NewScenePosition` dictionary. This tells the game where to send the player when using a door.
   - Example: `{ new D("Tino2", "Door 2"), new D("Tino", "Door 2") }`
   - This specifies that the door 'Door 2' in the scene 'Tino2' should send the player to the scene 'Tino' and position them at the door 'Door 2'.

>Note: remember to give each door a unique name in the scene. You can rename a door by selecting it and pressing F2 or right-clicking and selecting Rename.

## How to add scene transition (fade in/out) to a scene <a name='transition'/>

1. Copy the prefab `Assets\Tino\Transition\Prefabs\Transition`into your scene. The scene should now fade-in whenever it is loaded.

## How to use HUD <a name='hud'/>

1. Copy the prefab `Assets\Tino\HUD\Prefabs\HUD` to a scene.
   - Shows a unit of health for each ten points of max. health
   - Missing health will still show on the bar but the color will be dimmed.

## How to use Save Points <a name='save-points'/>

1. Copy the prefab `Assets\Tino\Save\Prefabs\SavePoint` to a scene.
   - If a player walks up to one and presses 'Up', the light should turn from yellow to green which signals that the players progress has been saved.
   - Position it wherever you want.
>Note: See [Items](#items) section for details on how to an item to what gets saved in between sessions.

## How to use items <a name='items'/>

1. Copy one of the prefabs in `Assets\Tino\Items\Prefabs` into a scene.
   - Position it wherever you want.
1. Open up `Assets\Tino\Player\Scripts\WorldState.cs` in your text editor.
1. In the WorldState static object, add an element to the `SceneItemState` dictionary. This tells the game to keep track of what has happened to a certain item. If it gets picked up and you save, it won't be there next time you load the game.
   - Example: `{ new I("Tino", "HPRefill 1"), true }`
   - This specifies that the item 'HPRefill 1' in scene 'Tino should show up by default (`true`) but will disappear after it has been picked up.

## How to use Dialogue <a name='dialogue'/>
1. Copy prefab in `Assets\Tino\Dialogue\Prefabs\` into a scene.
1. Call the static method `Dialogue.Queue(string[] lines)` from anywhere. Each line passed should appear on the screen as a single screen of text. You can cycle through the dialogue with the space key.
> Example: `Dialogue.Queue(new string[] { "Max. Health increased by 5" });` taken from HPMaxUp.cs should show one screen of text. They press space once and the game resumes.