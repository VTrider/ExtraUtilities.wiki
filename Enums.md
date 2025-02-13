This page details the provided enums with Extra Utilities (symbolic constants to be used with certain functions to make the code clearer)

# Defaults

```lua
exu.DEFAULTS = {
    COEFF_BALLISTIC = 4.9,
    GRAVITY_VECTOR = SetVector(0, -9.8, 0),
    RETICLE_RANGE = 200,
    SAT_MAX_ZOOM = 8,
    SAT_MIN_ZOOM = 2,
    SAT_PAN_SPEED = 1250
}
```

# Difficulty

```lua
exu.DIFFICULTY = {
    VERY_EASY = 0,
    EASY = 1,
    MEDIUM = 2,
    HARD = 3,
    VERY_HARD = 4
}
```

# Ogre
```lua
exu.OGRE = {
    HEADLIGHT_COLOR = {
        R = 1.0,
        G = 1.0,
        B = 1.0
    },
    HEADLIGHT_RANGE = {
        INNER_ANGLE = 0.1745,
        OUTER_ANGLE = 0.3490,
        FALLOFF = 1.0
    }
}
```

# Radar

```lua
exu.RADAR= {
    MINIMAP = 0,
    RADAR = 1
}
```

# Satellite

```lua
exu.SATELLITE = {
    DISABLED = 0,
    ENABLED = 1
}
```