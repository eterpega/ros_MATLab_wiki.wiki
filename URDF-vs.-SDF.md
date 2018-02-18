## Table Of Contents   
 - [URDF vs. SDF](#urdf-vs-sdf)  
 - [](#)
 - [](#)
 - [](#)
 - [Additional Readings](#additional-readings)   

## URDF vs. SDF  
  * ### URDF(Unified Robot Description Format)
    - An XML format for representing a robot model
    - [TBD]
    - [TBD]
    - 

  * ### SDF(Simulation Description Format)
    - An XML format that describes objects and environments for robot simulators, visualization, and control 
    - It contains a complete description for everything from the world level down to the robot level, including:
        - Scene: Ambient lighting, sky properties, shadows.  
        - Physics: Gravity, time step, physics engine.  
        - Models: Collection of links, collision objects, joints, and sensors.  
        - Lights: Point, spot, and directional light sources.  
        - Plugins: World, model, sensor, and system plugins.	 
        - http://gazebosim.org/sdf.html  

  * ### URDF vs. SDF
    - URDF can only specify the kinematic and dynamic properties of a single robot in isolation
        - URDF can not specify the pose of the robot itself within a world
        - It cannot specify objects that are not robots, such as lights, heightmaps, etc.
        - Lacks friction and other properties
    - SDF is a complete description for everything from the world level down to the robot level


## URDF structure

## SDF structure