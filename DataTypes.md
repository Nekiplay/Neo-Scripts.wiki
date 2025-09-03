# ItemData

is_empty (boolean)

count (number)

max_count (number)

name (string)

skyblock_id (string)

is_damageable (boolean)
is_stackable (boolean)
is_enchantable (boolean)

damage (number (optional if is_damageable))
max_damage (number (optional if is_damageable))


# EntityData

id (string)

uuid (string)

name (string)

type (string)

x (number)

y (number)

z (number)

velocity_x (number)

velocity_y (number)

velocity_z (number)

width (number)

height (number)

yaw (number)

pitch (number)

is_on_ground (boolean)

is_touching_water (boolean)

is_in_lava (boolean)

is_sneaking (boolean)

is_sprinting (boolean)

age (number)

distance_to_player (number)

main_hand ([ItemData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#itemdata))

off_hand ([ItemData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#itemdata))

head ([ItemData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#itemdata))

chest ([ItemData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#itemdata))

legs ([ItemData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#itemdata))

feet ([ItemData](https://github.com/Nekiplay/Hypixel-Cry/wiki/DataTypes#itemdata))

# BlockData

id (number)

name (string)

hardness (number)

blast_resistance (number)

is_solid (boolean)

is_liquid (boolean)

has_collision (boolean)

is_air (boolean)