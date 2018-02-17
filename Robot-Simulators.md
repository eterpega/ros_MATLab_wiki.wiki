# Robot Simulators
TOC
 1. [1.로봇 시뮬레이터 종류](## 1. 로봇 시뮬레이터 종류)
 2. [2.접촉 모델](## 2. 접촉모델(Contact model))
 
## 1. 로봇 시뮬레이터 종류
 - ODE(Open Dynamics Engine) 
 - Gazebo
 - WeBot
 - RoboticsLab
 - RecurDyn
 - MSC. ADAMS
 - etc.,

| Software | Software license | Physics engine | Platforms supported |
|------|---|---|---|
| Gazebo | Apache 2.0 | ODE/Bullet/Simbody/DART | Linux, macOS, Windows |
| Webot | Non-free | based on ODE | Linux, macOS, Windows |
| V-Rep | Proprietary/GNU GPL | ODE/Bullet/Vortex/Newton | Linux, macOS, Windows |
| OpenRAVE | GNU LGPL | ODE/Bullet | Linux, macOS, Windows |
| OpenHRP | Eclipse | ODE/Internal | Linux, Windows |
| RoboticsLab |  | | |
- <https://en.wikipedia.org/wiki/Robotics_simulator>
- 

### (참고) License  [상세참고](http://blog.naver.com/occidere/220850682345)
    - GNU GPL(General Public License)
    - BSD (Berkeley Software Distribution) License
    - MIT License
    - Apache License
    - MPL (Mozilla Public License) 
    - etc.,
      



## 2. 접촉모델(Contact model)  
   - Ref1)  (Springer book) Contact Force Models for Multibody Dynamics

[link](http://images.slideplayer.com/14/4294487/slides/slide_5.jpg)  
<img src="http://images.slideplayer.com/14/4294487/slides/slide_5.jpg" width="60%">

 - LCP (<==ODE etc.,)
 - Hertz (<==

Hertz model is an idealized model of material defoamtion and contact forces for spherical surfaces that is often applied as an explicit penalty force. 
LCP attemps to resolve all contact forces simultaneously when collisions are detected. 


---


