MTTR doesn't come with an editor because you already have a lot of choices for 3D modelling and JSON editing. However you can use the sandbox to reload and test your asset using the `MTTR_data/stage` folder

You'll need to place in it:
1. An OBJ file containing 2 children named `Body` and `Body_end`
2. An associated MTL if needed (can be empty)
3. An `asset.json` file referencing the model

You can find a sample in the `Samples` directory of this repo

To reload the staging asset just hit the new button in the sandbox main area, an item and an enemy holding a copy of it will spawn (they have a different hand hold position than the player). It's now easy to create a weapon but you'll need some work to make it well integrated, see [how to build a ref](Refs-definition)

A weapon ref is composed of a base ref and a child weapon ref, check [the sample file](../blob/master/Samples/asset.json) if needed

### Limitations
* At the moment only one handed melee weapons are supported
* Sometimes the enemy used to test weapon will pick it up using the wrong hand, hit the button again
* Each time a custom weapon is created a harmless (I guess) `NullReferenceException` will occur, I need to find a workaround

### How to use ingame weapons as a reference?
1. Install [this fork](https://discord.com/channels/276735587044556802/276739929961398272/1479068660537757716) of the Unity Explorer in your plugins (both dll)
2. Boot the game, you can open/close the menu using F7
3. Load the sandbox, pause the game using ESC
4. Search and open an instance of Weapon class (see image below)
5. Check the values, mess with them using apply. Auto update is disabled by default you need to click "Update displayed values" if you need it

<img width="1849"  alt="weapon_instance" src="https://github.com/user-attachments/assets/d7023630-ef89-43ed-a51c-0183da4dccdc" />

When searching for an item it's always the parent (ex `MeatCleaver`) not the child with a related name (ex `cleaver`). If you break something just restart the level, you'll need to search again tho