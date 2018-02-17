# Robot Simulators
## Table Of Contents   
 1. [로봇 시뮬레이터 종류](#1-로봇-시뮬레이터-종류)
 2. [접촉 모델(Contact model)](#2-접촉-모델)
 

## 1. 로봇 시뮬레이터 종류
 - ODE(Open Dynamics Engine) 
 - Mujoco
 - **Gazebo** [ODE with velocity-based LCP + Bullet Collision + ..] 
 - WeBot
 - RoboticsLab
 - RecurDyn
 - MSC. ADAMS 
 - etc.,

| **Software** | **Software license** | **Physics engine** | **Platforms supported** |
|------|---|---|---|
| Gazebo | Apache 2.0 | ODE/Bullet/Simbody/DART | Linux, macOS, Windows |
| Webot | Non-free | based on ODE | Linux, macOS, Windows |
| V-Rep | Proprietary/GNU GPL | ODE/Bullet/Vortex/Newton | Linux, macOS, Windows |
| OpenRAVE | GNU LGPL | ODE/Bullet | Linux, macOS, Windows |
| OpenHRP | Eclipse | ODE/Internal | Linux, Windows |
| RoboticsLab | Proprietary | ODE/Bullet/etc | Windows |
| [TBD] | | | |
- <https://en.wikipedia.org/wiki/Robotics_simulator>
- 

### (참고) License  [상세참고](http://blog.naver.com/occidere/220850682345)
    - GNU GPL(General Public License)
    - BSD (Berkeley Software Distribution) License
    - MIT License
    - Apache License
    - MPL (Mozilla Public License) 
    - etc.,
      



## 2. 접촉 모델 
[Reference] (Springer book) Contact Force Models for Multibody Dynamics  
[original_image_link](http://images.slideplayer.com/14/4294487/slides/slide_5.jpg)  
<img src="http://images.slideplayer.com/14/4294487/slides/slide_5.jpg" width="60%">

 - **LCP(Linear Complementary Problem) Method** *[Rigid][Continuous Contact based]* <== ODE, Mujoco, etc.,
 - **Hertz Methtod** *[Elastic][Impact model & penalty based]* <== MBD, FEM, etc.,
 - etc.,

Hertz model is an idealized model of material defoamtion and contact forces for spherical surfaces that is often applied as an explicit penalty force. 
LCP attemps to resolve all contact forces simultaneously when collisions are detected. 


---

[ICRA2015] Simulation Tools for Model-Based Robotics: Comparison of Bullet, Havok, MuJoCo, ODE and PhysX  
<https://homes.cs.washington.edu/~todorov/papers/ErezICRA15.pdf>


