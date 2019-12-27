# Let's install the Murasaki library into your Nucleo!
On this page, we explain how to install the Murasaki library to your Nucleo based project. 

![Nucleo 64](images/nucleo-64.png)
![Nucleo 144](images/nucleo-144.png)

## Contents
* Prerequisite
* Code Generation by STM32CubeIDE
* Clone and install Murasaki
* Nucleo 64 Specific work
* Test the program

## Prerequisite
### Environment and tool
The followings are the test environment of the procedure on this page. 
 * Ubuntu 16.04 LTS
 * STM32CubeIDE 1.1.0

## Code generation by STM32 CubeIDE
We use STM32 Cube IDE to generate an application skeleton. The following are the procedure to generate. 

### Create a new project
At first, create an project by CubeIDE. The Nucleo board name can be searched incrementally. 
* Menu -> File -> New -> STM32 Project
* Select a target board

![Selecting the Nucleo Board](images/2019-11-06_07-12.png)

### Set project language to C++
The Murasaki library is a C++ class collection. We have to choose C++ as a project language. 
* Select C++ as the project type.
* Click Finish to generate a project.
* The configurator automatically starts

![Selecting Language](images/2019-11-06_07-13.png)

### Configure the FreeRTOS
The Murasaki library utilizes the FreeRTOS. This is not an option but essential. 
* Open the Middleware group
* Click FreeRTOS
* Choose CMSIS_V1 as an interface.
* Set the memory size
    * The min Stack Size: 512
    * The heap size: larger than 16kB

The task stack size depends on your algorithm in the task. For the LED blinking and message output by printf, 256byte is enough. 

![Configuring FreeRTOS](images/2019-11-06_07-16.png)

### Configure the CPU cache (CORTEX-M7 only)
CORTEX-M7 core has several mechanisms to accelerate memory. Access. This is required only for Cortex-M7. And sometimes it's different between the CORTEX-M7 based microprocessor. 
* Open System Core.
* Click Cortex-M7.
* Open Cortex Interface Settings.
* Enable all features. 

![Configuring caches](images/2019-11-06_07-17.png)

### Configure the Timebase
The default time base of the STM32 Cube HAL is SYSTICK. But the SYSTICK timer is used by FreeRTOS. To avoid trouble, we have to change the timer for the time base. 

* Open System Core.
* Click SYS.
* Choose TIMxx as Timebase Source.
    * You may want to use largest xx (ex: TIM14).
    * SYSTICK is occupied by FreeRTOS. This time base for HAL should not be SYSTICK.

![Configuring Timebase](images/2019-11-06_07-18.png)

### Configure the UART DMA
The UART class of the Murasaki library uses DMA. Thus, Configuring the DMA is essential. The usage of DMA is up to the class. See the API documentation of the Murasaki. 

* Click UART3 ( UART2 for Nucleo 64)
* Select DMA Settings
* Add DMA and configure it as TX
* Add DMA and configure it as RX

![UART DMA](images/2019-11-06_07-20.png)

### Configure the UART interrupt
The UART class of the Murasaki library uses interrupt. Thus, enabling the interrupt is essential.

* Select NVIC Settings
* Check UARTx Global interrupt

![image/2019-11-06_07-20_1.png](UART interrupt)

### Configure the Clock ( F722 only )
The Firmware for Nucleo F722 has [a bug on the clock configuration](https://community.st.com/s/question/0D70X000007Pg5q/bug-report-cubemx-generated-stm32f722-code-gives-broken-character-on-uart-tx). We have to fix it before generating code. 
* Select Clock configuration
* Change Input Frequency to 8Mhz
* Change HCLK to 216MHz 

![Configure the F722 clock](images/2019-11-06_07-21.png)

### Generate the code
* Click the gear icon to generate.
![Generate the code](images/2019-11-06_07-22.png)

### Build for sure
* Click the project.
* Ctrl-B to build
![Test build](images/2019-11-06_07-23.png)

## Clone and install Murasaki

### copy the murasaki repository address
* open murasaki project in the github
* Click Clone or download
* Copy the URL
```
https://github.com/suikan4github/murasaki
```
![Address to copy](images/2019-11-06_07-25.png)

### Clone the murasaki repository
* Open the shell window
* Go to the project directory
* Run following command :
```
git clone url-of-the-repository
```
![Clone the repository](images/2019-11-06_07-30.png)

### Install murasaki to the project
* Run the following command
```
cd murasaki
./install
```
### Refresh the project
* Go back to the CubeIDE
* Click the project
* Type F5 to refresh.
* The murasaki directory appears. 

![Refreshing project](images/2019-11-06_07-34.png)

### Add an include path
* Open the Project Properties
* C/C++ General -> Paths and Symbols -> Includes -> GNU C++
* Click Add button
* Add murasaki/Inc

![Include path](image/2019-11-06_07-35.png)

### Add a source path
* In the Paths and Symbols.
* Click Source Location tab.
* Click Add Folder... button.
* Choose murasaki/Src.
* Click OK
![Source path](images/2019-11-06_07-36.png)

### Let's build
* Close Project Properties.
* Type F5 to build.
* Build without problem (Except Nucleo 64)
![Building](images/2019-11-06_07-37.png)

## Nucleo 64 Specific work

### Comparison 

Nucleo 144
* UART3 for USB serial.
* LD2 for status. 
Nucleo 64
* UART2 for USB serial
* LD2/3/4 for status.

### Fix the UART ( Nucleo 64 only)
* Open Src/murasaki_platform.cpp.
* Substitute all UART3 with UART2.

![Fixing UART](images/2019-11-06_08-04.png)

### Fix the LD ( Nucleo 64 only)
* In Src/murasaki_platform.cpp.
* Substitute all LD2 with LD3 ( or LD4 ). 

![Fix the LD file](images/2019-11-06_08-05.png)

### Let's build again (Nucleo 64 only)
* Save the file.
* Choose the project.
* Type F5 to build.
* Build without problem (Except Nucleo 64)

![Building](images/2019-11-06_07-37.png)

## Test the program 
### Invoke the debugger
* Choose the project
* Debug As STM32 MCU C/C++ Application
![Invoking debugger](images/2019-11-06_07-45.png)

### Confirm the Debug Configuration
* Just confirmation,
* Nothing to do.

![Debug configuration](images/2019-11-06_07-45_1.png)

### Run the debugger
* Wait a second until the Debugger becomes ready.
* Then, click Run button.
* You must see the LD blinks
    * LD2 : Nucleo 144
    * LD3 : Nucleo 64

![Run](images/2019-11-06_07-45_1.png)
