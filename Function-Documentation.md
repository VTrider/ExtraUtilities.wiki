# Functions

This page contains documentation for the primary extra utilities functions.

## Important Misc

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

## Environment

```cpp
VECTOR_3D GetGravity()
```
Gets the current value of the gravity velocity vector.

```cpp
void SetGravity(float x, float y, float z)
```
Sets the current gravity velocity vector. This affects all units owned by the local player.

## Reticle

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

## Satellite

```cpp
bool GetSatState()
```

```cpp
VECTOR_3D GetSatCursorPos()
```

```cpp
VECTOR_3D GetSatCamPos()
```

```cpp
VECTOR_3D GetSatClickPos()
```

```cpp
float GetSatPanSpeed()
```

```cpp
void SetSatPanSpeed(float speed)
```

```cpp
float GetMinSatZoom()
```

```cpp
void SetMinSatZoom(float zoom)
```

```cpp
float GetMaxSatZoom()
```

```cpp
void SetMaxSatZoom(float zoom)
```

```cpp
float GetSatZoom()
```

```cpp
void SetSatZoom(float zoom)
```

## Radar

```cpp
int GetRadarState()
```

```cpp
void SetRadarState(int state)
```

## Camera

```cpp
float GetZoomFactor(string camera)
```

```cpp
void SetZoomFactor(float factor, string camera)
```

```cpp
float GetMinZoomFactor()
```

```cpp
void SetMinZoomFactor(float factor)
```

```cpp
float GetMaxZoomFactor()
```

```cpp
void SetMaxZoomFactor(float factor)
```

## IO

```cpp
bool GetGameKey(string key)
```
Gets whether or not a key is held.

A full list of keys can be found [here](https://github.com/VTrider/ExtraUtilities/wiki/GetGameKey()-Keycodes).

## Misc

```cpp
long long GetSteam64()
```

```cpp
int GetWeaponMask()
```

```cpp
int GetLives()
```

```cpp
void SetLives(int lives)
```

## Play Options

```cpp
string GetDifficulty()
```

```cpp
void SetDifficulty(string difficulty)
```

```cpp
bool GetAutoLevel()
```

```cpp
void SetAutoLevel(bool newAL)
```

```cpp
bool GetTLI()
```

```cpp
void SetTLI(bool newTLI)
```

```cpp
bool GetReverseMouse()
```

```cpp
void SetReverseMouse(bool newMouse)
```