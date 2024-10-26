This page contains documentation for structs. They correspond 1:1 with the tables in lua, except for padding if it exists.

***

### Fog

```cpp
struct Fog
{
	float r;
	float g;
	float b;
	std::uint8_t padding[4];
	float start;
	float ending;
};
```