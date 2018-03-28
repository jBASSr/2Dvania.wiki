##### [How to use doors](#how-to-use-doors)
##### [How to add scene transition (fade in/out) to a scene](#transition)
##### [How to use HUD](#hud)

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
1. In the WorldState static object, add an element to the NewScenePosition dictionary. This tells the game where to send the player when using a door.
   - Example: `{ new D("Tino2", "Door 2"), new D("Tino", "Door 2") }`
   - This specifies that the door 'Door 2' in the scene 'Tino2' should send the player to the scene 'Tino' and position them at the door 'Door 2'.

>Note: remember to give each door a unique name in the scene. You can rename a door by selecting it and pressing F2 or right-clicking and selecting Rename.

## How to add scene transition (fade in/out) to a scene <a name='transition'/>

1. Copy the prefab `Assets\Tino\Transition\Prefabs\Transition`into your scene. The scene should now fade-in whenever it is loaded.

## How to use HUD <a name='hud'/>

1. Copy the prefab `Assets\Tino\HUD\Prefabs\HUD` to a scene.
   - Shows a unit of health for each ten points of max. health
   - Missing health will still show on the bar but the color will be dimmed.