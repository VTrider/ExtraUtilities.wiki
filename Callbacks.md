This page contains documentation for the Extra Utilities callback functions. Use them the same way you'd use CreateObject()/AddPlayer() etc, define the body in your script to utilize the values.

Note: Errors inside of a callback function will invoke the lua panic rather than the standard bz error, which will make the game exit, so take care to test incrementally and write solid code to avoid painful debugging.

***

# AddScrap

```lua
function AddScrap(team: number, amount: number) -> nil
```
This function is called every time Team::AddScrap is called internally, it captures the team number of the operation as well as the integer amount of scrap. This is called any time the scrap counter changes, so this includes scavenger dropoff, building units, as well as cancelling units mid-build which will refund their scrap. Spending scrap will simply pass in a negative amount.

# BulletHit

```lua
function BulletHit(odf: string, shooter: handle?, hitObject: handle?, transform: matrix) -> nil
```
This function is called every time Bullet::Hit is called internally, use it to capture the odf of the ordnance, the handle of the shooter, the handle of the target that was hit (if it exists), and the transform matrix of the bullet when it hit. It does not capture bouncing ordnance like MDM mortars and splinters (though it will capture an MDM impacting a ship and the splinter spinner shots), as well as explosion damage. Untested in multiplayer, but will likely fire off on ANY bullet impacts even ones from remote players, so you may have to filter by shooter. Note for mods: in rare cases the shooter parameter can be nil, the cause is currently unknown.

# BulletInit

```lua
function BulletInit(odf: string, shooter: handle?, transform: matrix) -> nil
```
This function is called every time Bullet::Init is called internally. It captures the following parameters for most ordnance (Bullet class is the base class of the majority of attacks excluding some specials like thumper and laying any of the mine items). One note about continuous beam weapons like flash cannon is that this is only called when first firing, and it is not called during the rest of the attack. Note for mods: in rare cases the shooter parameter can be nil, the cause is currently unknown.