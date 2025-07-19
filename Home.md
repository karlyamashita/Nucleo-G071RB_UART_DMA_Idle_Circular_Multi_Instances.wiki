Welcome to the Nucleo-G071RB_UART_DMA_Idle_Circular_Multi_Instances wiki!

This project is a spin off of my original [UART DMA with Idle In Circular Mode](https://github.com/karlyamashita/Nucleo-G071RB_UART_DMA_Idle_Circular/wiki) mode. 

The process of receiving data is the same for this project with just a few adjustments to the UART data structure to use pointers to buffers now. That way the buffers and queues can be defined with different sizes. 

Because we are using data structure for the UART, you can have multiple UART instances which makes it easier to handle the data during the interrupts.
* You can see in the code, there are 2 instances created, `uart1_msg` and `uart2_mg`. 
* With the defines, you can change the size of the queue. If you are expecting a burst of messages, you can increase the size of the queue to help buffer all the messages without losing any. 
```
#define UART1_DMA_RX_QUEUE_SIZE 4 // queue size
#define UART1_DMA_TX_QUEUE_SIZE 4
UART_DMA_Data uart1_dmaDataRxQueue[UART1_DMA_RX_QUEUE_SIZE] = {0};
UART_DMA_Data uart1_dmaDataTxQueue[UART1_DMA_TX_QUEUE_SIZE] = {0};

UART_DMA_Struct_t uart1_msg =
{
	.huart = &huart1,
	.rx.queueSize = UART1_DMA_RX_QUEUE_SIZE,
	.rx.msgQueue = uart1_dmaDataRxQueue,
	.tx.queueSize = UART1_DMA_TX_QUEUE_SIZE,
	.tx.msgQueue = uart1_dmaDataTxQueue,
	.dma.dmaPtr.SkipOverFlow = true
};


#define UART2_DMA_RX_QUEUE_SIZE 8 // queue size
#define UART2_DMA_TX_QUEUE_SIZE 4
UART_DMA_Data uart2_dmaDataRxQueue[UART2_DMA_RX_QUEUE_SIZE] = {0};
UART_DMA_Data uart2_dmaDataTxQueue[UART2_DMA_TX_QUEUE_SIZE] = {0};

UART_DMA_Struct_t uart2_msg =
{
	.huart = &huart2,
	.rx.queueSize = UART2_DMA_RX_QUEUE_SIZE,
	.rx.msgQueue = uart2_dmaDataRxQueue,
	.tx.queueSize = UART2_DMA_TX_QUEUE_SIZE,
	.tx.msgQueue = uart2_dmaDataTxQueue,
	.dma.dmaPtr.SkipOverFlow = true
};
```


#### What this project will demonstrate.
* The VCP Port will be the `master` UART and UART1 will be the `slave`.
* I'll be using Docklight for both `master` and `slave` ports.
  * The `master` will send a specific message over the VCP port.
    * The FW will parse messages from the `master` and send the message to the `slave`.
  * We'll set up Docklight `slave` port using an USB-Serial Adapter to look for that specific message from the `master` and send back a reply. 


### Block Diagram
Here is the block diagram on how the Nucleo board is set up using the VCP and a USB-Serial adapter, both connected by USB cable to a PC. There are 2 instances of Docklight open with each one using the appropriate COM port for communication.<br>
<img width="1067" height="633" alt="Image" src="https://github.com/user-attachments/assets/f660e349-2a49-43a3-bac0-16d3c1e05683" />

***

#### This is the Docklight `master`. 
* It is set up to send a message `slave:are you there?` when you click the send button 
* If the STM32 receives a message that it is looking for in the parsing routine, it'll return the copy of the message it received, with an `OK`.
* At the same time it'll forward the message through USART1 to Docklight `slave`.
<img width="867" height="160" alt="Image" src="https://github.com/user-attachments/assets/d5828107-74aa-4e3f-9c22-de8ef2d05bcf" /> 

***

#### This is the Docklight `slave`. 
* Docklight will be set up for loopback.
* You can see that it received `are you there?` from the STM32 on UART1. 
* Docklight is set up to auto reply with `master:I'm the slave` when it receives a specific `Recieve Sequence`. In this case, it is `are you there?`. So `master:I'm the slave` is sent from Docklight back to STM32 on UART1.
* The STM32 replies what it received on UART1 with an `OK`.
<img width="976" height="230" alt="Image" src="https://github.com/user-attachments/assets/6ede38fa-6c33-4251-b2e5-21d466f258c8" />

***

As you can see in the Docklight `master` image, the STM32 later receives the message `master:I'm the slave` on UART1 from the Docklight `slave`. Then the STM32 forwards the message `I'm the slave` to the VCP port. 