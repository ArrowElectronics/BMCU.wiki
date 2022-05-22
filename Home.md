# CONTENTS

***  

## Table of Contents
[1. DOCUMENT DETAILS](https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details)    
&nbsp;&nbsp;&nbsp;&nbsp;[1.1 Document History](https://github.com/ArrowElectronics/BCMU/wiki/#11-document-history)     
&nbsp;&nbsp;&nbsp;&nbsp;[1.2 Definition, Acronyms and Abbreviations](https://github.com/ArrowElectronics/BCMU/wiki/#12-definition-acronyms-and-abbreviations)    
[2. INTRODUCTION](https://github.com/ArrowElectronics/BCMU/wiki/#2-introduction)     
[3. BMS SYSTEM SETUP](https://github.com/ArrowElectronics/BCMU/wiki/#3-bms-system-setup)     
&nbsp;&nbsp;&nbsp;&nbsp;[3.1 SOFTWARE SETUP](https://github.com/ArrowElectronics/BCMU/wiki/#31-software-setup)     
&nbsp;&nbsp;&nbsp;&nbsp;[3.2 HARDWARE SETUP](https://github.com/ArrowElectronics/BCMU/wiki/#32-hardware-setup)     
[4. REFERENCES](https://github.com/ArrowElectronics/BCMU/wiki/#4-references)     

  
***

***
## Figures

Figure 1: BMS Master Unit    
Figure 2: EVAL-ADBMS1818 Slave    
Figure 3: BMS Master Block Diagram    
Figure 4: BMS Master GUI    
Figure 5: GUI - PC/Host Configuration Tab    
Figure 6: GUI - Board Tab    

***

***
## Tables

Table 1: Document History    
Table 2: Definition, Acronyms and Abbreviations    
Table 3: BMS Master System Software Components    
Table 4: BMS Master System Hardware Components    
Table 5: Reference links    

***

## 1. Document Details
### &emsp; 1.1	Document History     

| **Version** ||  **Author**  ||  **Reviewer**  |  **Approver**  |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
|| **Name** | **Date(DD-MM-YYYY)** | **Name** | **Date(DD-MM-YYYY)** | **Name** | **Date(DD-MM-YYYY)** |    

| **Version** | **Description Of Changes** |
| :--- | :--- |
| Draft 0.1 | Newly Created |
  
_**Table 1. Document History**_    
     
### &emsp; 1.2	Definition, Acronyms and Abbreviations     

| **Definition/Acronym/Abbreviation** | **Description** |
| :--- | :--- |
| BMS 	| Battery Management System |  
| GPIO	| General Purpose input/output |  
| I2C	| Inter-Integrated Circuit |  
| UART 	| Universal Asynchronous Receiver-Transmitter |  
| SPI	| Serial Peripheral Interface |  
| USB	| Universal Serial Bus |  
| CAN	| Controlled Area Network |  
| PC	| Personal Computer |
  
_**Table 2.   Definition, Acronyms and Abbreviations**_    
     

## 2. INTRODUCTION  

The main function of a BMS is to keep the different cells of the battery pack inside their safe operating area. The ADBMS1818 solution described in this application note features the ADBMS1818, an Analog Devices, Inc., cell monitoring IC.    

This application note introduces the ABMS1818 multicell battery stack monitor and the evaluation platform, which consists of the BMS master unit (see Figure 1: BMS Master Unit) and the ADBMS1818 slave unit (see Figure 2: EVAL-ADBMS1818 Slave). This application note also describes the system setup from a hardware and software perspective. Refer to the ADBMS1818 data sheet and the master unit documentation linked in the References section while using this application note.     

  ![Figure 1. BMS Master Unit](https://user-images.githubusercontent.com/90184840/169691513-abb619f0-cb0f-4864-9d40-443d0f0cc18f.png)   
_**Figure 1. BMS Master Unit**_    

  ![Figure 2. BMS Master Unit](https://user-images.githubusercontent.com/90184840/169691586-4f9f2e9b-dc47-473b-89bf-e5cdb8165bd1.png)   
_**Figure 2. EVAL-ADBMS1818 Slave**_    

## 3. BMS SYSTEM SETUP

This section describes the evaluation of the ADBMS1818 platform and lists the required steps for both hardware and software setup.

Figure 3: BMS Master Block Diagram shows the main elements and interconnections of the BMS system. The implementation (the number of slave units, the size of the battery) depend on the user application and specifications.
  
  ![Figure 3. BMS Master Block Diagram](https://user-images.githubusercontent.com/90184840/169691638-34f5e0f9-e5c1-4f07-8ecd-1ad8d082f94e.png)     
_**Figure 3. BMS Master Block Diagram**_    
     
### &emsp; 3.1 SOFTWARE SETUP     

  The software, documentation, and workspace required for software setup and use are all open source and free to download (see the References section).

  C-code files must be compiled to generate the firmware (the binary file) with which the microcontroller max32626 on ADI BMS Master board is flashed.     

| **BMS Master Software** | **Name** | **Function** |
| :--- | :--- | :--- |
| Maxim’s Software Toolchain 	| ARMCortexToolchain | This tool chain install’s maxim’s Eclipse IDE with required plugins |  
| Integrated Development Environment	| Eclipse | This component is used for compiling the whole project consisting of C/C++ files |  

  
_**Table 3.   BMS Master System Software Components**_    
     
Installation of Eclipse IDE.         
* Download & install ARM Cortex Toolchain from “[ARMCortexToolchain.exe](https://www.maximintegrated.com/en/design/software-description.html/swpart=SFW0001500A) ” and the version is 1.2.0 or above.     
* Run the above downloaded ARM Cortex Toolchain.     
* While installing it will ask to select the plugins. select all. It consists of Eclipse CDT, GNU Tools etc.., which are required for the project.     
* After Installation is done, in the installed folder under Maxim directory eclipse bat script will be available, run that script for using eclipse IDE.     


  
For building the project, follow the steps mentioned below.

* Download the BMS Firmware and extract the zip file.     
* Run Eclipse IDE.     
* Create a folder for workspace and select it as workspace location in Eclipse IDE.     
* Import the extracted project.     
* Add a run configuration in Eclipse IDE with required details such as **elf** location(“**build\BMS_Master.elf**”) in C/C++ application field of Main tab, set the executable field with “**openocd**”, config options with “**-s ${env_var:TOOLCHAIN_PATH}/share/openocd/scripts -f interface/ftdi/olimex-arm-usb-tiny-h.cfg -f target/MAX32625.cfg**” of Debugger tab.     
* Run the project on IDE.     
* After running the project, the BMS board has successfully programmed. It can be verified by manually examining “Status LED” on BMS board.     

**Running GUI:**

* Download BMS Master GUI zip and extract it.     
* Open the extracted BMS Master GUI folder and over there open the application named ADI_BMS_Master     
* After opening in the PC/Host configuration Tab set the required configuration data like OV, UV thresholds, COM port, baud rate, number of boards.     
* Check the GUI user guide for detailed information, check References for link     

![Figure 4. BMS Master GUI](https://user-images.githubusercontent.com/90184840/169692916-ced00fb2-b249-44d7-942b-626715fcf047.png)     
_**Figure 4. BMS Master GUI**_    
     
### &emsp; 3.2 HARDWARE SETUP     

This section focuses on the main elements that intercommunicate in the system. Check References  for the required hardware.     

| **Equipment** | **Manufacturer** | **Part Number** |
| :--- | :--- | :--- |
| BMS Master 	| Analog Devices | ADI BMS Master |
| EVAL-ADBMS1818 Slave board 	| Analog Devices | EVAL-ADBMS1818Z |  
| JTAG Debugger	| Olimex | ARM-USB-TINY-H |  
| Battery Simulator Board | Analog Devices	| DC2472A |
  
_**Table 4.   BMS Master System Hardware Components**_    

**BMS Master:**

The BMS master unit is comprised of the following main components:

* BMS Master consists of Microcontroller MAX32626ITK+ is present with ARM Cortex-M4 FPU Processor.     
* USB Interface is available on the board for communication as well as power supply source.     
* 2 IsoSPI ports and 2 Standard SPI(FRC) are available for communication with EVAL-ADBMS1818 slaves    
* Onboard EEPROM is provided, connected via I2C.     
* Arduino Shield connectors are available for extending the functionality of board.     
* Isolated CAN Interface is provided using a SPI to CAN controller.     

**JTAG Debugger:**     

JTAG Debugger and programmer is used for flashing the firmware on to the board through a 10-pin connector.

**EVAL-ADBMS1818 Slave board:**     

The ADBMS1818 is a multicell battery stack monitor that measures up to 18 series connected battery cells with a total measurement error of less than 3mV. The cell measurement range of 0V to 5V makes the ADBMS1818 suitable for most battery chemistries. All 18 cells can be measured in 290μs, and lower data acquisition rates can be selected for high noise reduction.     

Multiple ADBMS1818 devices can be connected in series, permitting simultaneous cell monitoring of long, high voltage battery strings. Each ADBMS1818 has an isoSPI interface for high speed, RF immune, long-distance communications. Multiple devices are connected in a daisy chain with one host processor connection for all devices. This daisy chain can be operated bidirectionally, ensuring communication integrity, even in the event of a fault along the communication path.     

The ADBMS1818 can be powered directly from the battery stack or from an isolated supply. The ADBMS1818 includes passive balancing for each cell, with individual PWM duty cycle control for each cell. Other features include an onboard 5V regulator, nine general purpose I/O lines and a sleep mode, where current consumption is reduced to 6μA.     

**Using the DC2472A 18-Cell Simulator Demo Board:**     

 The DC2472A USB powered board provides a simple battery stack simulator and can be used to mimic up to 18 cells connected in series. The number of output rails (cells) can be reduced and adjusted using the jumpers. This board simulates 1V5 and 4V2 per cell, which is suitable for several battery chemistries     



**Test Setup and Evaluation Results:**     

Make connections of the BMS Master boards with EVAL-ADBMS1818 boards as shown in Figure 3: BMS Master Block Diagram and then launch the GUI application and fill in the required details.     

After having started the GUI with configuration data, In first tab(PC/Host Configuration) stack voltage vs time graphs as plotted for each board as shown in Figure 5: GUI - PC/Host Configuration Tab     

In board tabs, real time cell voltages, gpio voltages are filled. The graph is plotted for the selected cells as shown in Figure 6: GUI - Board Tab     

![Figure 5. GUI - PC/Host Configuration Tab](https://user-images.githubusercontent.com/90184840/169693291-64d3b7b6-4347-4fe9-a377-b1d5b2394fb4.png)     
_**Figure 5. GUI - PC/Host Configuration Tab**_    

![Figure 6. GUI - Board Tab](https://user-images.githubusercontent.com/90184840/169693330-c0eafe81-1481-4239-9b1b-deb00d2b636d.png)     
_**Figure 6. GUI - Board Tab**_    

## 4. REFERENCES  
     
| **No.** | **Document** | **Path** |
| :--- | :--- | :--- |
| 1. | Firmware Code | [https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h](https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h) |
| 2. | Analog Devices | [https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h](https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h) |  
| 3. | GUI User Guide:  | [https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h](https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h) |  
| 4. | GUI Application: 	| [https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h](https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h) |  
| 5. | BMS Master Schematics: | [https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h](https://analog-my.sharepoint.com/:f:/r/personal/amina_bahri_analog_com/Documents/Energy%20BU/BMS/Project_with_ARROW/EIC_Arrow_ADI%20BMS%20Master/Software/Release%201.2?csf=1&web=1&e=Ung23h) |
  
_**Table 5.   Reference links**_    

     







     

