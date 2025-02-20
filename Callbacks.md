This page contains documentation for the Extra Utilities callback functions. Use them the same way you'd use CreateObject()/AddPlayer() etc, define the body in your script to utilize the values.

Note: Errors inside of a callback function will invoke the lua panic rather than the standard bz error, which will make the game exit, so take care to test incrementally and write solid code to avoid painful debugging.

***

# BulletHit

```lua
function BulletHit(ordnanceODF: string, shooter: handle, hitObject: handle?, transform: matrix) -> nil
```
This function is called every time Bullet::Hit is called internally, use it to capture the odf of the ordnance, the handle of the shooter, the handle of the target that was hit (if it exists), and the transform matrix of the bullet when it hit. It does not capture bouncing ordnance like MDM mortars and splinters (though it will capture an MDM impacting a ship and the splinter spinner shots), as well as explosion damage. Untested in multiplayer, but will likely fire off on ANY bullet impacts even ones from remote players, so you may have to filter by shooter.