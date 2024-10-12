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
float SetSmartCursorRange(float range)
```
Sets the current range of the smart cursor.

```cpp
float GetReticleAngle()
```
Gets the reticle angle of the local player ranging from -1.0 to 1.0. Aligned with the world not local rotation.