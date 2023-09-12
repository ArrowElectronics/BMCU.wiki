    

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

### &emsp; 1.1.1 Configuration     

#### &emsp; 1.1.1.1 COM Port     

     Use this field for setting the COM port which is created after hardware setup is done

