This page contains documentation for the primary extra utilities functions.

# Control Panel

```cpp
void SelectAdd(int handle) 
```
Adds the given unit to the local player's selection.

```cpp
void SelectNone()
```
Clears the local player's selection (equivalent to pressing tab with stock keybinds).

```cpp
void SelectOne(int handle)
```
Sets the local player's selection to the given handle and de-selects everything else.

# Environment

```cpp
VECTOR_3D GetGravity()
```
Gets the current value of the gravity velocity vector.

```cpp
void SetGravity(float x, float y, float z)
```
Sets the current gravity velocity vector. This affects all units owned by the local player.

# GameObject

```cpp
int GetHandle(GameObject* obj)
```
Converts a GameObject* into a handle that can be used in lua.

```cpp
GameObject* GetObj(int handle)
```
Converts a handle into a GameObject* that can be used in patching and debugging.

```cpp
void SetAsUser(int handle)
```
Sets the local player's user ship to the given handle.

```cpp
float GetRadarRange(int handle)
```
Gets the radar range of the given object (if it has a radar).

```cpp
void SetRadarRange(int handle, float range)
```
Sets the radar range of the given object.

```cpp
float GetRadarPeriod(int handle)
```
Gets the radar scan period for the given object (if it has a radar).

```cpp
void SetRadarPeriod(int handle, float period)
```
Sets the radar scsan period for the given object.

```cpp
float GetVelocJam(int handle)
```
Gets the velocjam value for the given object (in m/s).

```cpp
void SetVelocJam(int handle)
```
Sets the velocjam value for the given object.

# Multiplayer

```cpp
int GetLives()
```
Gets the local player's live count.

```cpp
void SetLives(int lives)
```
Sets the local player's live count (does not update the scoreboard until a live is lost).

# Ordnance

```cpp
float GetCoeffBallistic()
```
Gets the global ballistic coefficient (how much mortars drop, default 4.9f).

```cpp
void SetCoeffBallistic(coeff)
```
Sets the global ballistic coefficient.

# OS

```cpp
void MessageBox(string message)
```
Displays an application modal windows message box with the given message, useful for debugging.

```cpp
int, int GetScreenResolution()
```
Gets the screen resolution for the local user. First value in the multi-return is the width in pixels, second is the height.

# Patches

```cpp
bool GetShotConvergence()
```
Returns whether or not the hovercraft shot convergence patch is enabled.

```cpp
void SetShotConvergence(bool enabled)
```
Sets the hovercraft shot convergence patch true or false (default false).

# Play Options

Reminder, just because you _can_ change these settings via script doesn't mean you _should_ - these have accessibility implications and forcing TLI off for example can make the game frustrating to play.

```cpp
int GetDifficulty()
```
Gets the local player's difficulty setting.

```cpp
void SetDifficulty(int difficulty)
```
Sets the local player's difficulty setting. See the difficulty enum for options.

Note that it won't change what it says in the menu, but it will in fact change in-game. It also won't work in multiplayer where the difficulty is locked to very hard.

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

# Radar

```cpp
int GetRadarState()
```
Gets the state of the radar. Additional enum provided for constants.
0 = minimap
1 = radar

```cpp
void SetRadarState(int state)
```
Sets the current radar state.

# Reticle

```cpp
float GetReticleRange()
```
Gets the current range of the smart cursor (default 200m).

```cpp
void SetReticleRange(float range)
```
Sets the current range of the smart cursor.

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
Gets the satellite state of the local player. State enum provided.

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

# UNSUPPORTED BEYOND THIS WORK IN PROGRESS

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