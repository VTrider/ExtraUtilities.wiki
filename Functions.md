This page contains documentation for the primary extra utilities functions.

# Important Misc

```cpp
void SetAccessMode(int mode)
```

Sets the method for accessing the game's memory, valid
options:

* 0: (direct access - blazing fast but potentially unstable)
* 1: (windows api - much slower but potentially more stable)

Default is 0 (direct access).

```cpp
GameObject* GetObj(unsigned int handle)
```
Gets the GameObject* for the given handle, useful for debugging
reverse engineered stuff.

# Environment

```cpp
VECTOR_3D GetGravity()
```
Gets the current value of the gravity velocity vector.

```cpp
void SetGravity(float x, float y, float z)
```
Sets the current gravity velocity vector. This affects all units owned by the local player.

```cpp
Fog GetFog()
```
Gets the color, start, and end points of the map fog. See [Fog struct](https://github.com/VTrider/ExtraUtilities/wiki/Structs) for more info.

```cpp
void SetFog(float r, float g, float b, float start, float ending)
```

Sets the color, start, and end points of the map fog.

# Reticle

```cpp
float GetSmartCursorRange()
```
Gets the current range of the smart cursor (default 200m).

```cpp
void SetSmartCursorRange(float range)
```
Sets the current range of the smart cursor.

```cpp
float GetReticleAngle()
```
**DEPRECATED WILL BE REMOVED IN V1 IN FAVOR OF GetReticleMatrix()**

Gets the reticle angle of the local player ranging from -1.0 to 1.0. Aligned with the world not local rotation.

```cpp
VECTOR_3D GetReticlePos()
```
Gets the location on terrain of the player's reticle. 

Must be within smart reticle range, otherwise it will return the last known value.

Additionally, while looking at an object or into the sky it will return the last known value.

```cpp
void* GetReticleObject()
```
Gets the handle of the object under the local user's reticle, as well as the satellite cursor.
    
(The object that appears next to "SPACE No Action (object)" in the command interface).

The object must be within smart reticle range in order to be detected.

```cpp
MAT_3D GetReticleMatrix()
```
Gets the transform matrix of the reticle.

# Satellite

```cpp
bool GetSatState()
```
Gets the satellite state of the local player.

`1` = enabled

`0` = disabled

```cpp
VECTOR_3D GetSatCursorPos()
```
Gets the current position of the cursor in satellite view.

If satellite is disabled it will return the last known position of the cursor.

```cpp
VECTOR_3D GetSatCamPos()
```
Gets the current position of the player's camera in satellite view.

The Y coordinate becomes static when you pan the camera, otherwise it follows the player's Y coordinate.

```cpp
VECTOR_3D GetSatClickPos()
```
Gets the last position the player clicked in satellite view.

Persists after satellite is closed so be sure to handle this case.

```cpp
float GetSatPanSpeed()
```
Gets the current pan speed of satellite view.

Default = `1250`

```cpp
void SetSatPanSpeed(float speed)
```

Sets the current pan speed of satellite view.

Default = `1250`

```cpp
float GetMinSatZoom()
```

Gets the minimum zoom level of satellite view.

Default = `2`

```cpp
void SetMinSatZoom(float zoom)
```

Sets the minimum zoom level of satellite view.

Default = `2`

```cpp
float GetMaxSatZoom()
```

Gets the maximum zoom level of satellite view.

Default = `2`

```cpp
void SetMaxSatZoom(float zoom)
```
Sets the maximum zoom level of satellite view.

Default = `2`

```cpp
float GetSatZoom()
```
Gets the current zoom level of satellite view.

Default = `4`

```cpp
void SetSatZoom(float zoom)
```
Sets the current zoom level of satellite view.

Make sure to stay within the boundaries defined by min and max zoom, otherwise it'll cause issues.

# Radar

```cpp
int GetRadarState()
```
Gets the radar state of the local player.

`1` = radar, `0` = minimap

```cpp
void SetRadarState(int state)
```

Sets the radar state of the local player.

# Camera

```cpp
float GetZoomFactor(string camera)
```
Gets the zoom factor of the given camera.

Both cameras are tied together except for when you are in third person or freecam, then only the global cam will be active.

`'F'` (first person) or `'G'` (global)

```cpp
void SetZoomFactor(float factor, string camera)
```

Sets the zoom factor of the given camera.

Note this will override the min/max until the player tries to zoom with -+.

`'F'` (first person) or `'G'` (global)

```cpp
float GetMinZoomFactor()
```

Gets the minimum zoom factor for all cameras.

```cpp
void SetMinZoomFactor(float factor)
```

Sets the minimum zoom factor for all cameras.

```cpp
float GetMaxZoomFactor()
```

Gets the maximum zoom factor for all cameras.

```cpp
void SetMaxZoomFactor(float factor)
```

Sets the maximum zoom factor for all cameras.

# IO

```cpp
bool GetGameKey(string key)
```
Gets whether or not a key is held.

A full list of keys can be found [here](https://github.com/VTrider/ExtraUtilities/wiki/GetGameKey()-Keycodes).

# Misc

```cpp
long long GetSteam64()
```

Gets the Steam 64 ID of the local player.

```cpp
int GetWeaponMask()
```

Gets the weapon mask for the local user.

Uses a 0-based index (first weapon slot returns 0).

Note this isn't actually the weapon mask, just
the index of the selected weapon.

This might be updated in the future with a different 
name or maybe the "real" weapon mask.

```cpp
int GetLives()
```

Gets your current lives.

```cpp
void SetLives(int lives)
```
Sets your current lives.

Note: the display value doesn't update until you lose a life.

```cpp
float GetCoeffMortar()
```
Gets the arcing/gravity coefficient of all mortar weapons, higher values will result in more drop, 0 will make them fly completely straight.

Default = `4.9f`

```cpp
void SetCoeffMortar(float newCoeff)
```
Sets the arcing/gravity coefficient of all mortar weapons, higher values will result in more drop, 0 will make them fly completely straight.

Default = `4.9f`

```cpp
bool GetPlayerWeaponMask(int hardpoint)
```
Gets whether or not the player has the given hardpoint selected.

```cpp
void SetPlayerWeaponMask(int hardpoint, bool setting)
```
Selects (true) or deselects (false) the given hardpoint.

# Play Options

Reminder, just because you _can_ change these settings via script doesn't mean you _should_ - these have accessibility implications and forcing TLI off for example can make the game frustrating to play.

```cpp
string GetDifficulty()
```
Gets the local player's difficulty setting.

```cpp
void SetDifficulty(string difficulty)
```
Sets the local player's difficulty setting.

Note that it won't change what it says in the menu, but it will in fact change in-game. It also won't work in multiplayer where the difficulty is locked to very hard.

Difficulty as it appears in-game, e.g., `"Very Easy"`, `"Medium"`, `"Very Hard"`, etc.

```cpp
bool GetAutoLevel()
```
Gets the local player's automatic leveling setting.

```cpp
void SetAutoLevel(bool newAL)
```
Sets the local player's automatic leveling setting.

```cpp
bool GetTLI()
```
Gets the local player's target lead indicator setting.

```cpp
void SetTLI(bool newTLI)
```
Sets the local player's target lead indicator setting.

```cpp
bool GetReverseMouse()
```
Gets the local player's reverse mouse setting.

```cpp
void SetReverseMouse(bool newMouse)
```
Sets the local player's reverse mouse setting.

# Patches

```cpp
float GetScrapMultiplier()
```
Gets the current scrap multiplier.
Default in singleplayer = `1.0f`, multiplayer = `2.0f`

```cpp
void SetScrapMultiplier(float multiplier)
```
Sets the current scrap multiplier. Can take a float argument, scrap is rounded to the nearest whole number.

```cpp
bool GetGlobalTurbo()
```
Gets whether or not global turbo mode is enabled.
Default = `false`

```cpp
void SetGlobalTurbo(bool newTurbo)
```
Sets the global turbo mode, applies for both straight lines and pathing. (zero overhead - it's written in machine code!)

# Function Hooks

# Filesystem

```cpp
string GetWorkingDirectory()
```
Returns the absolute path of the Battlezone executable (should be the default game folder).

```cpp
void MakeDirectory(string name)
```
Creates an empty folder at the given location. 

NOTE: Use backslashes for path names.

```cpp
string FileRead(string fileName)
```
Reads the contents of the given file into a single formatted string.

```cpp
void FileWrite(string fileName, string content)
```
Writes the input string into the given file. 

NOTE: Overwrites ALL contents of the file, so save it before if you need to.