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