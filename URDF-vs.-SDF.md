## Table Of Contents   
 - [URDF vs. SDF](#urdf-vs-sdf)  
 - [URDF & SDF structure](#urdf-&-sdf-structure)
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


## URDF & SDF structure 

  * ### URDF structure

  * ### SDF structure  
    - 구성요소 
      - Links
         - 'Link'는 모델상의 하나의 body의 물리적인 속성을 포함한다.(바퀴,링크,실린더,구 등) 
         - 각각의 'link'는 다수의 collision, visual 및 sensor 요소를 하위요소로 가질 수 있다.
      - Collision
         - 'collision' 요소는 다른 요소와의 충돌을 체크하기 위한 geometry 요소를 지닌다.
         - 'collision geometry'는 단순형상 혹은 삼각형의 메쉬가 될 수 있다. (*.dae, *.stl)  
      - Visual
         - 'visual' 요소는 'link'요소의 시각화를 위해 사용되어 진다. (*.dae, *.stl 지원)
      - Inertial
         - 'inertial' 요소는 'link'의 동적 속성을 기술한다. (질량, 회전관성모멘트 등)
      - Sensor
         - 'sensor' 요소는 추가된 plugin을 통해 'world'로부터 특정 가상 센서의 데이터를 취득한다.
      - Joints
         - 'joint' 요소는 서로다른 두개의 'link'간의 구속관계를 표현한다. 
         - 'parent' 와 'child' 간의 회전축/이동조인트/고정조인트 등의 구속조건을 제공한다.
         - 'joint limit' 을 통해 조인트의 이동가능 범위를 제한한다.
      - Plugins
         - 모델을 제어하기 위해 'shared library'를 통해 기능을 부여한다..  


    - (example) Willowgarage World SDF File   
       ` $ roslaunch gazebo_ros willowgarage_world.launch `  
       ```{.xml}
       <launch>
         <!-- We resume the logic in empty_world.launch, changing only the name of the world to be launched -->
         <include file="$(find gazebo_ros)/launch/empty_world.launch">
           <arg name="world_name" value="worlds/willowgarage.world"/> <!-- Note: the world_name is with respect to GAZEBO_RESOURCE_PATH environmental variable -->
           <arg name="paused" value="false"/>
           <arg name="use_sim_time" value="true"/>
           <arg name="gui" value="true"/>
           <arg name="headless" value="false"/>
           <arg name="debug" value="false"/>
         </include>
       </launch>
       ```  

    - (example) Willowgarage Model SDF File  

       ```{.xml}
       <?xml version="1.0" ?>
       <sdf version="1.4">
         <model name="willowgarage">
           <static>true</static>
           <pose>-20 -20 0 0 0 0</pose>
           <link name="walls">
             <collision name="collision">
               <geometry>
                 <mesh>
                   <uri>model://willowgarage/meshes/willowgarage_collision.dae</uri>
                 </mesh>
               </geometry>
             </collision>
             <visual name="visual">
               <geometry>
                 <mesh>
                   <uri>model://willowgarage/meshes/willowgarage_visual.dae</uri>
                 </mesh>
               </geometry>
               <cast_shadows>false</cast_shadows>
             </visual>
           </link>
         </model>
       </sdf>  
       ```   
