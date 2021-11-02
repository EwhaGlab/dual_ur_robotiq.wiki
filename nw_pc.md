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