# CONTENTS

***  

## Table of Contents
1 [DOCUMENT DETAILS]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))    
&emsp;1.1 [Document History]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))     
&emsp;1.2 [Definition, Acronyms and Abbreviations]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))    
2 [INTRODUCTION]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))     
3 [BMS SYSTEM SETUP]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))     
&emsp;3.1 [SOFTWARE SETUP]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))     
&emsp;3.2 [HARDWARE SETUP]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))     
4 [REFERENCES]((https://github.com/ArrowElectronics/BCMU/wiki/#1-document-details))     

  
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
  
_Table 1. Document History_    
     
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
  
_Table 2.   Definition, Acronyms and Abbreviations_    
     

## 2. INTRODUCTION  

The main function of a BMS is to keep the different cells of the battery pack inside their safe operating area. The ADBMS1818 solution described in this application note features the ADBMS1818, an Analog Devices, Inc., cell monitoring IC.    

This application note introduces the ABMS1818 multicell battery stack monitor and the evaluation platform, which consists of the BMS master unit (see Figure 1: BMS Master Unit) and the ADBMS1818 slave unit (see Figure 2: EVAL-ADBMS1818 Slave). This application note also describes the system setup from a hardware and software perspective. Refer to the ADBMS1818 data sheet and the master unit documentation linked in the References section while using this application note.     

  ![Figure 1. BMS Master Unit](https://user-images.githubusercontent.com/90184840/169691513-abb619f0-cb0f-4864-9d40-443d0f0cc18f.png)   
_Figure 1. BMS Master Unit_    

  ![Figure 2. BMS Master Unit](https://user-images.githubusercontent.com/90184840/169691586-4f9f2e9b-dc47-473b-89bf-e5cdb8165bd1.png)   
_Figure 2. BMS Master Unit_    

## 3. BMS SYSTEM SETUP

This section describes the evaluation of the ADBMS1818 platform and lists the required steps for both hardware and software setup.

Figure 3: BMS Master Block Diagram shows the main elements and interconnections of the BMS system. The implementation (the number of slave units, the size of the battery) depend on the user application and specifications.
  
  ![Figure 3. BMS Master Block Diagram](https://user-images.githubusercontent.com/90184840/169691638-34f5e0f9-e5c1-4f07-8ecd-1ad8d082f94e.png)     
_Figure 3. BMS Master Block Diagram_    
     
### &emsp; 3.1 SOFTWARE SETUP     

  The software, documentation, and workspace required for software setup and use are all open source and free to download (see the References section).

  C-code files must be compiled to generate the firmware (the binary file) with which the microcontroller max32626 on ADI BMS Master board is flashed.
