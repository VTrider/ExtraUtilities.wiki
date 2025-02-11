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
```cpp
void SetGravity(VECTOR_3D v)
```
Sets the current gravity velocity vector. This affects all units owned by the local player. Can take either three number parameters or a bz vector userdata.

```cpp
Fog GetFog()
```
Returns a table with the current map [fog parameters.](https://github.com/VTrider/ExtraUtilities/wiki/Structs#fog)

```cpp
void SetFog(float r, float g, float b, float start, float ending)
```
Sets the current map fog parameters.

```cpp
Color GetSunAmbient()
```
Returns a table with the current [sun ambient parameters.](https://github.com/VTrider/ExtraUtilities/wiki/Structs#color)

```cpp
void SetSunAmbient(float r, float g, float b)
```
Sets the current map sun ambient parameters.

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

# IO

```cpp
bool GetGameKey(string key)
```
Gets whether or not a key is held.

A full list of keys can be found [here](https://github.com/VTrider/ExtraUtilities/wiki/GetGameKey()-Keycodes).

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

```cpp
bool GetGlobalTurbo()
```
Gets whether or not the global turbo mode patch is enabled (default false).

```cpp
void SetGlobalTurbo(bool enabled)
```
Sets the state of the global turbo mode patch.

# Play Option

Reminder, just because you _can_ change these settings via script doesn't mean you _should_ - these have accessibility implications and forcing TLI off for example can make the game frustrating to play.

```cpp
int GetDifficulty()
```
Gets the local player's difficulty setting.

```cpp
void SetDifficulty(int difficulty)
```
Sets the local player's difficulty setting. See the [difficulty enum](https://github.com/VTrider/ExtraUtilities/wiki/Enums#difficulty) for options.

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
Gets the state of the radar. See the [radar enum](https://github.com/VTrider/ExtraUtilities/wiki/Enums#difficulty) for options.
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
Gets the satellite state of the local player. See the [satellite enum](https://github.com/VTrider/ExtraUtilities/wiki/Enums#difficulty) for options.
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

# Steam

```cpp
string GetSteam64()
```
Gets the Steam 64 ID of the local player.

# Sound Options

```cpp
int GetMusicVolume()
```
Gets the value of the music slider from 0-10.

```cpp
int GetEffectsVolume()
```
Gets the value of the effects slider from 0-10.

```cpp
void SetEffectsVolume(int volume)
```
Sets the value of the effects slider from 0-10.

```cpp
int GetVoiceVolume()
```
Gets the value of the voice slider from 0-10.

```cpp
void SetVoiceVolume(int volume)
```
Sets the value of the voice slider from 0-10.

# UNSUPPORTED BEYOND THIS WORK IN PROGRESS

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



