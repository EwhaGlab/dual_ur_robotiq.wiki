## Yaesol's environment
PC: Unbuntu 18.04 with ROS melodic, RT kernel version 5.2.21  
Router: ipTIME T5008

## Prerequisites

Install Ubuntu and install real-time kernel.   
Install ROS following instructions provided [here]().  
Install Universal_Robots_ROS_Driver following instructions provided [here](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver).  

## Enables UR5e robot remote control
I tried to follow the UR ROS package description ([here](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver)), but robot PC keep shows "external control connection refused". Instead of using this method, I followed the method [here](https://www.clearpathrobotics.com/assets/guides/melodic/ur/ur_e_setup/ros.html).  

## Network Setup   

1. [Router Setup]()   
2. [ROS_MASTER PC Setup]()   

## Network Router Setup  
Use a router with more than 5 ports. I failed to use wifi network.  
I will use 192.168.1.* IPs for NW connection. Set the router IP like below.   

1. 192.168.0.1에 접속해서 Advanced Setup > LAN Setup의 LAN IP를 192.168.0.1 에서 192.168.1.1로 변경   

    <img src = "https://user-images.githubusercontent.com/6389003/139819175-39b664de-fa9a-4f4c-827b-b5b04a05d7fc.png" width="50%" height="50%">  

2. Apply 후 공유기 재부팅   
3. 192.168.1.1에 접속해서 아래와 같이 변경된 IP 확인   

    <img src = "https://user-images.githubusercontent.com/6389003/139819845-583a2fbb-8eae-48a5-91a1-1fce8b3a8416.png" width="50%" height="50%">  

## PC network setup  
PC is ROS_MASTER. Connect your PC and router with wired cable and manually setup the PC network as below:  

	|  Address           | Netmask         | Gateway         |
	|  :---------------: | :-------------: | :-------------: |
	|  192.168.1.2       |  255.255.255.0  |  192.168.1.1    |
   
Add following lines to ~/.bashrc:  
  ```sh
export ROS_IP=192.168.1.2
export ROS_MASTER_URI=http://$ROS_IP:11311
  ```

