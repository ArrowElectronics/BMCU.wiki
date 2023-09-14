    

## Running ADI BMS UI Application EXE:

* On the host computer, download BMCU Board GUI Executable(see the Reference Section).     
* Open the extracted BMCU Board GUI Executable folder navigate to Executable\BMS Application\BMS-GUI      
* Open the application named BMS-GUI.exe     
* Determine the COM port of the BMCU Board Unit by going to windows Device Manager.     
* After opening in the PC/Host configuration Tab set the required configuration data like OV, UV thresholds, COM port, number of boards.     
* Set the baud rate to 115200     
* Check the GUI user guide for detailed information, check References for link     

![Figure 5. BMCU Board GUI](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Figure_5_BMCU_Board_GUI.png)     
_**Figure 5. BMCU Board GUI**_    
     
## 1. GUI FlOW  

The following figure shows the top-level GUI communication flow.    

![GUI Measurement Flow](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/GUI_Measurement_Flow.png)     
_**GUI Measurement Flow**_    

    
     
### &emsp; 1.1 PC/Host Configuration Tab     

This is the first tab, use this tab for setting the required configuration data and then click connect button. NOTE: This UI works for atmost 3 boards, hence select boards is limited to 3 and and after disconnecting if different configuration data needs to be filled(specific to boards) then restart GUI.    

![Configuration Tab](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Configuration_tab.png)     
_**Configuration Tab**_    

After Connect button is pressed the system tabs and board tabs will be created and Connect button name will change to Disconnect.       

### &emsp;1.1.1 Configuration     

#### &emsp; 1.1.1.1 COM Port     

Use this field for setting the COM port which is created after hardware setup is done.     

#### &emsp; 1.1.1.2 Baud Rate     

Baud rate (115200) is available for now and it will work fine.     

#### &emsp; 1.1.1.3 No of Boards     

Use this drop down for selecting the number of ADBMS boards you wish to connect and monitor.     

#### &emsp; 1.1.1.4 Sample Rate     

This field is for frequency of at which the readings need to be updated in GUI.     

#### &emsp; 1.1.1.5 Under Voltage     

Use this field for setting under voltage threshold that should be given in units V, with respect to this UV faults will occur.     

#### &emsp; 1.1.1.6 Over Voltage     

Use this field for setting over voltage threshold that should be given in units V, with respect to this OV faults will occur.     

#### &emsp; 1.1.1.7 Connect/Disconnect     

* For connect operation fill in the required configuration details and click on Connect button. 
* After clicking on Connect button, it will change to Disconnect button and board tabs, BMS-CTRL tabs will be created. 
* For disconnect operation click on Disconnect button. 
* After clicking on Disconnect button, it will change to Connect button.    

![Configuration Tab After Connect](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Configuration_tab_After_Connect.png)     
_**Configuration Tab After Connect**_    
     
#### &emsp; 1.1.1.8 Start/Stop     

* Click on the Start button for starting the measurement
* After clicking on Start button, it will change to Stop button and Stack graph in Host configuration starts plotting with respect to the board’s stack voltage, readings and graph in the board tabs will be updated as per its value.
* For stop operation click on Stop button.
* After clicking on Stop button, it will change to Start button.    

![Configuration Tab After Start](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Configuration_tab_After_Start.png)     
_**Configuration Tab After Start**_        

### &emsp;1.1.2 System Status     

This field indicates the whole system status with the following 2 sub fields.    

![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/System_status_1.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/System_status_2.png)         
     
### &emsp; 1.2 ADBMS Board Tab     

* Maximum boards supported by this GUI is 3  
* Depending on the board count specified in configuration data, that number of board tabs are created having one board selected for each tab.  
* For monitoring a particular board, click on that numbered board tab.    

![Board Tab with Graph](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Board_tab_with_Graph.png)     
_**Board Tab with Graph**_    
     
### &emsp; 1.2.1 Faults     

* These faults are board specific faults.    

![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_1.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_2.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_3.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_4.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_5.png)         


