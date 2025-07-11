Welcome to the Nucleo-G071RB_UART_DMA_Idle_Circular_Multi_Instances wiki!

This project is a spin off of my original [UART DMA with Idle In Circular Mode](https://github.com/karlyamashita/Nucleo-G071RB_UART_DMA_Idle_Circular/wiki) mode. 
* I've made adjustments to the UART data structure to use pointers to buffers that way the buffers and queues can be defined with different sizes. 
* You can have multiple UART instances which makes it easier to handle the data during the interrupts.

