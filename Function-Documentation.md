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

Default is 0 (direct access)

```cpp
GameObject* GetObj(unsigned int handle)
```
Gets the GameObject* for the given handle, useful for debugging
reverse engineered stuff

## Environment

```cpp
VECTOR_3D GetGravity()
```
Gets the current value of the gravity velocity vector
