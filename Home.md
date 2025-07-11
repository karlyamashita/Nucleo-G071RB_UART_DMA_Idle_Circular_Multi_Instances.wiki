Welcome to the Nucleo-G071RB_UART_DMA_Idle_Circular_Multi_Instances wiki!

This project is a spin off of my original [UART DMA with Idle In Circular Mode](https://github.com/karlyamashita/Nucleo-G071RB_UART_DMA_Idle_Circular/wiki) mode. 
* I've made adjustments to the UART data structure to use pointers to buffers that way the buffers and queues can be defined with different sizes. 
* You can have multiple UART instances which makes it easier to handle the data during the interrupts.
* The VCP Port will be the `master` UART and UART1 will be the `slave`.
* I'll be using Docklight for both `master` and `slave` ports.
  * The `master` will send a specific message over the VCP port.
    * The FW will parse messages from the `master` and send the message to the `slave`.
  * We'll set up Docklight `slave` port to look for that specific message from the `master` and send back a reply. 

