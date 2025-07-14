Welcome to the Nucleo-G071RB_UART_DMA_Idle_Circular_Multi_Instances wiki!

This project is a spin off of my original [UART DMA with Idle In Circular Mode](https://github.com/karlyamashita/Nucleo-G071RB_UART_DMA_Idle_Circular/wiki) mode. 

The process of receiving data is the same for this project with just a few adjustments to the UART data structure to use pointers to buffers now. That way the buffers and queues can be defined with different sizes. 

Because we are using data structure for the UART, you can have multiple UART instances which makes it easier to handle the data during the interrupts.

What this project will demonstrate.
* The VCP Port will be the `master` UART and UART1 will be the `slave`.
* I'll be using Docklight for both `master` and `slave` ports.
  * The `master` will send a specific message over the VCP port.
    * The FW will parse messages from the `master` and send the message to the `slave`.
  * We'll set up Docklight `slave` port using an USB-Serial Adapter to look for that specific message from the `master` and send back a reply. 


### Block Diagram
Here is the block diagram on how the Nucleo board is set up using the VCP and a USB-Serial adapter, both connected by USB cable to a PC. There are 2 instances of Docklight open with each one using the appropriate COM port for communication.<br>
<img width="1067" height="633" alt="Image" src="https://github.com/user-attachments/assets/f660e349-2a49-43a3-bac0-16d3c1e05683" />

***

This is the Docklight `master`. 
* It is set up to send a message `slave:are you there?` 
* If the STM32 receives a message that it is looking for in the parsing routine, it'll return the copy of the message it received, with an `OK`.
* At the same time it'll transmit the message through USART1 to Docklight `slave`.
<img width="867" height="160" alt="Image" src="https://github.com/user-attachments/assets/d5828107-74aa-4e3f-9c22-de8ef2d05bcf" /> 

***

This is the Docklight `slave`. 
* Docklight will be set up for loopback.
* Docklight is set up to auto reply with `master:I'm the slave` when it receives a specific `Recieve Sequence`. In this case, it is `are you there?`
* The `master` replies what it received with an `OK`.
<img width="976" height="230" alt="Image" src="https://github.com/user-attachments/assets/6ede38fa-6c33-4251-b2e5-21d466f258c8" />

***

As you can see in the `master` image, the `master` later receives the message `master:I'm the slave` from the `slave` 