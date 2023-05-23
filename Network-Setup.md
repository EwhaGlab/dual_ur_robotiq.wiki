# Network Setup

Currently all the setups are done in wired connection. Router with more than 5 ports is required. 

We use the IP address `192.168.1.X` space for the connection. Current IP setup is as below.

<img src = "https://github.com/EwhaGlab/dual_ur_robotiq/blob/ac05c245f872111933111e6f6e45e9faa80b3169/etc/img/network_setup.jpg" width=60%>  


## Router Setup

1. Access `192.168.0.1` to setup the router. (Initial)

2. Change the IP address in Advanced Setup > LAN Setup to `192.168.1.1`.

    <img src = "https://user-images.githubusercontent.com/6389003/139819175-39b664de-fa9a-4f4c-827b-b5b04a05d7fc.png" width="50%" height="50%">  

3. Click **Save** and **Apply**.

Once it is applied, you will now be able to access the router with the address `192.168.1.1`.

## PC Setup

1.  Connect a network cable from the router to your PC. 

2. In the wired network setting, change the IPv4 method to **Manual**. Change the setting as below:

	|  Address           | Netmask         | Gateway         |
	|  :---------------: | :-------------: | :-------------: |
	|  192.168.1.*2*     |  255.255.255.0  |  192.168.1.1     |

3. Add following lines to ~/.bashrc:  
    ```sh
    export ROS_IP=192.168.1.2
    export ROS_MASTER_URI=http://$ROS_IP:11311
    ```


## Gripper Setup

1. Open the USB 2.0 cover in the gripper and connect the gripper and PC using a USB cable,  

    ![image001](https://user-images.githubusercontent.com/6389003/152950755-ea4ffbbb-6ad3-4ae2-a8df-dee0bf5a8cba.png)

2. Change the IP address using **Robotiq User Interface software**. 
    
    You can find the software in [here](https://robotiq.com/products/3-finger-adaptive-robot-gripper), Download files > Universal Robots > Software > Robotiq User Interface.

    ![image002](https://user-images.githubusercontent.com/6389003/152950855-85719cf4-11e4-47ef-a44c-4f735226e14e.png)
  

