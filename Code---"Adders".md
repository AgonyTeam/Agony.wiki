# "Adder" Functions
#### `Agony:addPickup(int type, int var, int sub, *function pickupF, *function spawnF, *function updateF)`   
Takes the type information (`type`, `var`iant, `sub`type) of the custom pick up and three optional functions.   

`pickupF` is called when the player is close enough to the entity. Proximity detection, entity removal and animation is handled automatically, so this function only needs to contain additional code like e.g. playing a sound.   
This function can take a few arguments:   
- `player`: `EntityPlayer` object   
- `sound`: `SFXManager` object   
- `data`: EntityData of the PickUp   
- `sprite`: `Sprite` object of the PickUp   
- `ent`: the PickUp as an `Entity` object   

Example:   
```Lua
function example:onPickup(player, sound, data, sprite, ent)
    --do something
    sound:Play(SoundEffect.SOUND_BOSS2_BUBBLES, 1, 0, false, 1)
    player:AnimateHappy()
end
```

`spawnF` is called for every entity in the room that does not match the type information of the current pickup and has just appeared.   
This function can take two arguments:   
- `ent`: 'Entity' object of the Entity   
- `rng`: 'RNG' object of the Entity (DropRNG)   

Example:
```Lua
function example:replacePickup(ent, rng)
	if ent.Type == EntityType.ENTITY_PICKUP and ent.Variant == PickupVariant.PICKUP_COIN and ent.SubType ~= CoinSubType.AGONY_EXAMPLE and ent:GetSprite():IsPlaying("Appear") and rng:RandomFloat() <= (1/22) then
		Isaac.Spawn(ent.Type, ent.Variant, CoinSubType.AGONY_EXAMPLE, ent.Position, ent.Velocity, nil)
		ent:Remove()
	end	
end
```

`updateF` gets called every frame for every PickUp of the specified type.   
Takes the same arguments as `pickupF`. For examples, see `pickupF`.

Then, to add the custom pickup, at the end of the pickup's lua file do:   
```Lua
Agony:addPickup(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COIN, CoinSubType.AGONY_EXAMPLE, example.opPickup, example.replacePickup, nil)
```
***
#### `Sprite, int Agony:addToRender(string anm2, string animName, *Vector pos, *int fps)`
Adds an animation to the render queue.
Takes a path to an animation file and an animation name. Optional arguments is the position and the fps.
Position defaults to `Vector(0,0)` and the fps to `60`.   
Returns a Sprite and the index of the animation in the queue.
***
#### `Agony:AddEternal(int EntityType, int Variant, string Name)`  _**!!Probably reworked soon!!**_
Adds an entry to the `EternalsList` table.
***
#### `Agony:addDelayedFunction(time, func, data, *cancelOnRoomChange)`
Adds a `func` to the `delayedFunctions` table. `func(data)` will be run when `dfTime` is equal to `time`.   
Optionally the function trigger can be canceled when entering a new room by passing `true` for `cancelOnRoomChange`.
***
#### `Agony:addHelperCallback(callbackType, func, arg)`
Runs 'func' when `callbackType` is triggered. 'arg' can be specified to only call on specific conditions of the callback.   
See _[[Helper Callbacks|Helper Callbacks]]_ for a list of all available callbacks.
## Deprecated Soon