    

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

![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/System_status_1_.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/System_status_2_.png)         
     
### &emsp; 1.2 ADBMS Board Tab     

* Maximum boards supported by this GUI is 3  
* Depending on the board count specified in configuration data, that number of board tabs are created having one board selected for each tab.  
* For monitoring a particular board, click on that numbered board tab.    

![Board Tab with Graph](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Board_tab_with_Graph.png)     
_**Board Tab with Graph**_    
     
### &emsp; 1.2.1 Faults     

* These faults are board specific faults.    

![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_1_.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_2_.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_3_.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_4_.png)         
![](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/Faults_5_.png)         

   
     
### &emsp; 1.2.2 Cell Voltages     

* The fields under this section displays the cell voltages of each cell from cell-1(C1V) to cell- 18(C18V).         

### &emsp; 1.2.3 GPIO Voltages     

* The fields under this section displays the gpio voltages of each gpio from gpio-1(G1V) to gpio- 9(G9V).         

### &emsp; 1.2.4 Stat Value     

#### &emsp; 1.2.4.1 Stack(voltage)     

* This field indicates the current board’s total cell voltage.         

#### &emsp; 1.2.4.2 ITMP     

* This field indicates the current board’s Internal Die Temperature value.         

#### &emsp; 1.2.4.3 VregA     

* This field indicates the current board’s analog power supply voltage value.         

#### &emsp; 1.2.4.4 VregD     

* This field indicates the current board’s digital power supply voltage value.         

#### &emsp; 1.2.4.5 REV     

* This field indicates the current board’s revision number.         

#### &emsp; 1.2.4.6 MUXFAIL     

* This field indicates the current board’s mux fail status after having self-test.         

#### &emsp; 1.2.4.7 THSD     

* This field indicates the current board’s thermal shutdown status.         

### &emsp; 1.2.5 Cell/Stack Voltage measurement     

* Time[s] vs Voltage[V] is present on right side of the tab, to check the graph of a particular cell first click on the Start Graph button and check the required cell’s field.     
* For cell voltage within the range the cells color will be in white color and for UV and OV the cell will be filled with the respective fault’s color.    

### &emsp; 1.3 BMS Control Unit     

* This tab consists of the block diagram of all the ADI parts used in this project.    
* Each ADI part block is connected to it’s respective webpage.    
* Click on a particular ADI part block takes to the product page.    
* At left bottom corner a button with name “Click here for Schematics” is available    

 NOTE: Schematics link need to be updated for this button.(From source code need to assign link to variable “link_of_Schematics_str“ from constant.py file)     
  
![BMS Control Unit Reference](https://github.com/ArrowElectronics/BMCU/blob/Development/Wiki/images/BMS_Control_Unit_Reference.png)     
_**BMS Control Unit Reference**_    
     
## 2. KNOWN ISSUES AND LIMITATIONS

1. The GUI works for a maximum of 3 boards.    
2. For the first time, opening GUI application will take some time to load.    
3. Once UI is started with specific configuration then to load a different configuration (COM port, no. of boards so on), restart the UI.    
4. After hitting “Connect” button on the “PC Configuration Tab”, GUI takes few seconds to update
status and may be unresponsive for few seconds.    
5. Cell Open Wire detection algorithm does not give expected results.    

## GUI Software Development    

* If you have not already downloaded the repository, go here: https://github.com/ArrowElectronics/BMCU/tree/Development    
* Download and unzip the zip file    
* Navigate to BMCU-Development\Source\ADI_BMS_UI
