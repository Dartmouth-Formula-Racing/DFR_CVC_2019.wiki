### Overview
The CVC firmware uses [FreeRTOS](https://www.freertos.org/) to implement a real-time operating system (RTOS). We
selected our operating system for its ability to meet our system’s strict timing requirements, its
extensive support documentation, and its scalability. Using FreeRTOS, the program is structured
as multiple concurrent tasks. Each task is a separate thread of execution, and the scheduling of
tasks is managed by FreeRTOS. Tasks may be set to execute at specified frequencies, or may be
triggered by events (such as a message being added to a queue). The FreeRTOS API makes the
creation and control of tasks simple, allowing for the easy addition of new features to the
controller. However, the decision to use FreeRTOS increased the difficulty of our program
design, as additional precautions had to be taken in order to ensure thread safety. In the early
stages of firmware development, we created a demo program using FreeRTOS to run a simple
LED-blinking task. This program served as the basis for our FreeRTOS implementation, which
currently includes the following tasks:

### Tasks
| Task | Function | Execution |
| ---- | -------- | --------- |
| Init_Task | Initialize peripherals and logging; create all other tasks | One-time execution at start of program |
| CAN_Rx_Task | Parse incoming CAN messages and add to CAN inputs table | Executes when message is added to Rx queue |
| CAN_Tx_Task | Send outgoing CAN messages | Executes when message is added to Tx queue | 
| PLC_Routine_Task | Initiates SPI transmission to send/receive discrete 12V I/Os | Executes at 100 Hz |
| _20_ms_Task | Logs data to file on SD card | Executes at 50 Hz |
| _10_ms_Task | High-level state machine, torque commands, and high-speed safety monitoring | Executes at 100 Hz | | _50_ms_Task | Low-speed safety monitoring | Executes at 20 Hz |
 
