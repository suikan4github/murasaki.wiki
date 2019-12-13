# Let's install murasaki into your Nucleo!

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
 * Ubuntu 16.04 LTS
 * STM32CubeIDE 1.1.0

## Code generation by STM32CubeIDE

### Create a new project
* Menu -> File -> New -> STM32 Project
* Select a board

![Selecting the Nucleo Board](images/2019-11-06_07-12.png)

### Set project language to C++
* Select C++ as project type.
* Click Finish to generate a project.
* The configurator automatically starts

![Selecting Language](images/2019-11-06_07-13.png)

### Configure the FreeRTOS

* Open the Middleware group
* Click FreeRTOS
* Choose CMSIS_V1 as interface.
* Set the memory size
    * The min Stack Size : 512
    * The heap size : larger than 16kB

![Configuring FreeRTOS](images/2019-11-06_07-16.png)

### Configure the CPU cache (CORTEX-M7 only)
* Open System Core.
* Click Cortex-M7.
* Open Cortex Interface Settings.
* Enable all features. 

![Configuring caches](images/2019-11-06_07-17.png)

### Configure the Timebase
* Open System Core.
* Click SYS.
* Choose TIMxx as Timebase Source.
    * You may want to use largest xx (ex: TIM14).
    * SYSTICK is occupied by FreeRTOS. This time base for HAL should not be SYSTICK.

![Configuring Timebase](images/2019-11-06_07-18.png)

### Configure the UART DMA
* Click UART3 ( UART2 for Nucleo 64)
* Select DMA Settings
* Add DMA and configure it as TX
* Add DMA and configure it as RX

![UART DMA](images/2019-11-06_07-20.png)

### Configure the UART interrupt
* Select NVIC Settings
* Check UARTx Global interrupt

![image/2019-11-06_07-20_1.png](UART interrupt)

### Configure the Clock ( F722 only )
* Nucleo F722 has bug on the clock configuration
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

![Refreshing project](image/2019-11-06_07-34.png)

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
![Source path](image/2019-11-06_07-36.png)

### Let's build
* Close Project Properties.
* Type F5 to build.
* Build without problem (Except Nucleo 64)
![Building](image/2019-11-06_07-37.png)
