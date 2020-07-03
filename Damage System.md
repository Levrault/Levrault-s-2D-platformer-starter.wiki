I used GDQuest's DamageSource and hitbox system, you can find it their [github](https://github.com/GDQuest/godot-platformer-2d )Here how it works (the same thing can be apply to an enemy). 

`AttackFactory`will create a `DamageSource` when called. If `DamageSource` encounter an `Hitbox` it will communicate with the `Stats` node to reduce the character's health.

![damage_system](./docs/damage_system.png)

## FallLimitArea

`FallLimitArea` is simply an `DamageSource` with `is_instantkill` set to true. It use the line collision shape.