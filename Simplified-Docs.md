# Description
The spawner is split into 2 classes; the parent BulletSpawner and child RadialBulletSpawner.\
The bullet spawner is split into 2 classes; 

    - BulletSpawner [Parent]: helper functions and handles the bullet pool
    - RadialBulletSpawner [Inherited]: handles all spawner_type specific logic

The spawner itself is an Area2D and all bullets are child CollisionShapes/Sprites.

# Editor Properties:
- visual: enable _draw updates
- bullet_res [REQUIRED]: resource containing bullet stats and bullet scene
- local_bullets: allows bullets to be controlled by spawn_points rather than be shot. disabling shoots all bullets stored in local_pool with updated direction.
- pool_size: number of bullets instanced and cached in pool
- point_count: number of spawn_points on arc
- bullet_scale_modifier: randomizes each bullet's scale
- bullet_speed_modifier: randomizes each bullet's speed
- spawn_mode: changes general shape of bullet spawn
    * Radial: arc/circle
    * Line: single line at center arc point
    * MultiLine: one line at each point on the arc
- aim_mode: 
    * Off
    * Target: aim towards specified target
        * global_bullet_angle == true :: changes direction relative to spawner position
        * global_bullet_angle == false :: changes each spawn point's direction
- line_mode: updates where line connects to circle
    * Center
    * End
- rand_spawn_point: randomizes spawn point position
- line_point_count: number of spawn points on a line
- radius: size of circle
- line_length: ~
- point_curve: alters spawn points on Line/MultiLine to have an "easing" effect
- arc_width_degrees: angular width of arc
- arc_rotation_degress: local rotation of arc
- offset: offset on x axis from origin
- offset_rotation: rotation of offset around origin
- bullet_angle: adjusted angle of spawn point
- line_angle: adjusted angle of line around it's arc position
- rand_bullet_angle:
    * ZeroToSign: randomize bullet angle from current value to 0 (-150, 0) or (20, 0)
    * FullRange: randomize from bullet angle to negative bullet angle (-150, 150)
- global_bullet_angle: override all spawn point to face same direction relative to bullet angle
