# Let's install the Murasaki library into your Nucleo!
On this page, we explain how to install the Murasaki library to your Nucleo based project. 

![Nucleo 64](images/nucleo-64.png)
![Nucleo 144](images/nucleo-144.png)

## Contents
1. [Prerequisite](#prerequisite)
1. [Code Generation by STM32 CubeIDE](#code-generation-by-stm32-cubeide)
1. [Clone and install Murasaki](#clone-and-install-murasaki)
1. [Nucleo 64 Specific work](#nucleo-64-specific-work)
1. [Test the program](#test-the-program)

## Prerequisite
### Environment and tool
The followings are the test environment of the procedure on this page. 
 1. Ubuntu 16.04 LTS / 18.04 LTS ( Windows 10 WSL is OK )
 1. STM32CubeIDE 1.3.0

## Code generation by STM32 CubeIDE
We use STM32 Cube IDE to generate an application skeleton. The following are the procedure to generate. 

### Create a new project
At first, create a project by CubeIDE. You can search the Nucleo board name incrementally. 
1. Menu -> File -> New -> STM32 Project
1. Select a target board

![Selecting the Nucleo Board](images/2019-11-06_07-12.png)

### Set project language to C++
The Murasaki library is a C++ class collection. We have to choose C++ as a project language. 
1. Select C++ as the project type.
1. Click Finish to generate a project.
1. The configurator automatically starts

![Selecting Language](images/2019-11-06_07-13.png)

### Configure the FreeRTOS
The Murasaki library utilizes the FreeRTOS. Using RTOS is not an option but essential. 
1. Open the Middleware group
1. Click FreeRTOS
1. Choose CMSIS_V1 as an interface.
1. Set the memory size
    1. The min Stack Size: 256
    1. The heap size: larger than 16kB

The task stack size depends on your algorithm in the task. For the LED blinking and message output by printf, 256byte is enough. 

![Configuring FreeRTOS](images/2019-11-06_07-16.png)

### Configure the CPU cache (CORTEX-M7 only)
CORTEX-M7 core has several mechanisms to accelerate memory access. This configuration is required only for Cortex-M7. And sometimes it's different between the CORTEX-M7 based microprocessor. 
1. Open System Core.
1. Click Cortex-M7.
1. Open Cortex Interface Settings.
1. Enable all features. 

![Configuring caches](images/2019-11-06_07-17.png)

### Configure the Timebase
The default time base of the STM32 Cube HAL is SYSTICK. But the SYSTICK timer is used by FreeRTOS. To avoid trouble, we have to change the timer for the time base. 

1. Open System Core.
1. Click SYS.
1. Choose TIMxx as Timebase Source.
    1. You may want to use the largest xx (ex: TIM14).
    1. FreeRTOS occupy SYSTICK. This time base for HAL should not be SYSTICK.

![Configuring Timebase](images/2019-11-06_07-18.png)

### Configure the UART DMA
The UART class of the Murasaki library uses DMA. Thus, Configuring the DMA is essential. The different class has their own DMA usage. See the API documentation of the Murasaki. 

1. Click UART3 ( UART2 for Nucleo 64)
1. Select DMA Settings
1. Add DMA and set it as TX
1. Add DMA and set it as RX

![UART DMA](images/2019-11-06_07-20.png)

### Configure the UART interrupt
The UART class of the Murasaki library uses interrupt. Thus, enabling the interrupt is essential.

1. Select NVIC Settings
1. Check UARTx Global interrupt

![UART interrupt](images/2019-11-06_07-20_1.png)

### Configure the Clock ( F722 only )
The Firmware for Nucleo F722 has [a bug on the clock configuration](https://community.st.com/s/question/0D70X000007Pg5q/bug-report-cubemx-generated-stm32f722-code-gives-broken-character-on-uart-tx). We have to fix it before generating code. 
1. Select Clock configuration
1. Change Input Frequency to 8Mhz
1. Change HCLK to 216MHz 

![Configure the F722 clock](images/2019-11-06_07-21.png)

### Workaround for DMA initialization bug (CubeIDE v1.1.0~)
The CubeIDE v1.1.0 has [bug on the DMA initialization order](https://community.st.com/s/question/0D50X0000Bmob3uSQA/dma-not-working-in-cubemx-generated-code-order-of-initialization). We have to apply a workaround to use the DMA in the Murasaki library. 

1. Select the "Project manager" tab. 
1. Select "Advanced Settings"
1. Select "MX_DMA_Init."
1. Then, click the button at the right-bottom of scree to raise the order of MX_DMA_Init higher. Make it right after the SystemClock_Config.

![Fix the DMA initialization bug](images/2019-12-27_18-31.png) 

### Generate the code
1. Click the gear icon to generate.
![Generate the code](images/2019-11-06_07-22.png)

### Build for sure
Once the code is generated, you can build it. Build it for sure. 
1. Click the project.
1. Ctrl-B to build
![Test build](images/2019-11-06_07-23.png)

## Clone and install Murasaki
In this section, we clone the Murasaki repository.

### copy the Murasaki repository address
First, open the Murasaki project and get the project repository address. Note that we recommend you get the URL of the HTTPS protocol. 

1. open Murasaki project in the GitHub
1. Click Clone or download
1. Copy the URL
```
https://github.com/suikan4github/murasaki
```
![Address to copy](images/2019-11-06_07-25.png)

### Clone the Murasaki repository
1. Open the shell window
1. Go to the project directory
1. Run following command :
```
git clone URL-of-the-repository
```
If you are using  Windows 10 command line, run following command (Assuming WSL is installed) :
```
wsl git clone URL-of-the-repository
```
![Clone the repository](images/2019-11-06_07-30.png)

### Install Murasaki to the project
The installer copies the template of the code to the appropriate directory, and then, insert the hook in the existing code to allow to run the Murasaki application. 
1. Run the following command
```
cd murasaki
./install
```
If you are using  Windows 10 command line, run following command (Assuming WSL is installed) :
```
cd murasaki
wsl ./install
```
### Refresh the project
The installation is done in the command-line shell, to reflect the result, we have to refresh the IDE. 
1. Go back to the CubeIDE
1. Click the project
1. Type F5 to refresh.
1. The Murasaki directory appears. 

![Refreshing project](images/2019-11-06_07-34.png)

### Add an include path
We have to add the include directory to the project property because the Murasaki include directory is not in the existing include path, by default. 

1. Open the Project Properties
1. C/C++ General -> Paths and Symbols -> Includes -> GNU C++
1. Click Add button
1. Add "murasaki/Inc"

![Include path](images/2019-11-06_07-35.png)

### Add a source path
Same as the include path, we have to add a source path. 

1. In the Paths and Symbols.
1. Click the Source Location tab.
1. Click Add Folder... button.
1. Choose murasaki/Src.
1. Click OK
![Source path](images/2019-11-06_07-36.png)

### Let's build
1. Close Project Properties.
1. Type F5 to build.
1. Build without problem (Except Nucleo 64)
![Building](images/2019-11-06_07-37.png)

## Nucleo 64 Specific work
Nucleo 64 series are using different UART and LED port compared to the Nucleo 144.

### Comparison 

Nucleo 144
1. UART3 for USB serial.
1. LD2 for status. 

Nucleo 64
1. UART2/3 for USB serial
1. LD2/3/4 for status.

### Fix the UART ( Nucleo 64 only)
1. Check the appropriate UART number by Nucleo Document. 
1. Confirm the device handle name ( huart# ) in main.c.
1.  Open Src/murasaki_platform.cpp.
1. Substitute all UART3 with the console UART.

![Fixing UART](images/2019-11-06_08-04.png)

### Fix the LD ( Nucleo 64 only)
1. In Src/murasaki_platform.cpp.
1. Substitute all LD2 with LD3 ( or LD4 ). 

![Fix the LD file](images/2019-11-06_08-05.png)

### Let's build again (Nucleo 64 only)
1. Save the file.
1. Choose the project.
1. Type F5 to build.
1. Build without problem (Except Nucleo 64)

![Building](images/2019-11-06_07-37.png)

## Test the program 
### Invoke the debugger
1. Choose the project
1. Debug As STM32 MCU C/C++ Application
![Invoking debugger](images/2019-11-06_07-45.png)

### Confirm the Debug Configuration
1. Just confirmation,
1. Nothing to do.

![Debug configuration](images/2019-11-06_07-45_1.png)

### Run the debugger
1. Wait a second until the Debugger becomes ready.
1. Then, click the Run button.
1. You must see the LD blinks
    1. LD2: Nucleo 144
    1. LD2, 3 or 4: Nucleo 64

![Run](images/2019-11-06_07-45_1.png)