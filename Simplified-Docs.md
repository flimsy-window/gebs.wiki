# Description
The spawner is comprised of 2 important nodes; the spawner and bullet container.
* The spawner calculates all of the positional information for the bullet.
* The bullet container stores the bullet node in the SceneTree, handles pooling, and acts as the physics body for all child bullets.

The spawner stores a reference of all bullets it's allotted, and doesn't communicate with the bullet container outside of initial setup.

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

# Notes:
* When using the _draw helper, spawn points and directions are calculates every frame. Normally they are only calculated when a property changed, to increase performance.
* This wasn't designed for handling Touhou level of bullets. It should be able to handle ~3500 simple bullets before significant frame drops (depending on hardware), but for comfort, I prefer to stay around 1000 - 1500 if I even need that many for a pattern. If more bullets are required, a good starting optimization would be to remove bullets from the scene tree and control them directly from the bullet container and physics server.

