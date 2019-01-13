**BEWARE: THIS IS A WORK IN PROGRESS. CODE IS NOT AVAILABLE YET!**

***

A regular node will consume around **30mA of power** continually while sitting there and waiting for messages to process (Arduino Pro Mini @ 5V, MCP2515 CAN bus interface, MCP2551 transceiver). This can add up quickly if you have a network with many nodes. 

By removing the power LED and regulator from the Arduino you can save a few milliamps. But if you send the MCU, the CAN bus interface and the transceiver into sleep mode, the power consumption will go down to **only 210µA.** This is a big improvement! The node will still be able to receive messages. It wakes up, processes the message and goes back to sleep. 

There is only one downside: Because it takes some time for the node to wake up properly, the first message is usually lost. To solve this problem, we included the option to send a special wakeup message before each normal message. The receiving node will notice the activity on the bus and stay awake for a configurable amount of time (200ms is enough) to wait for the ‘real’ message. 
## CAN bus library
In order to bring the MCP2515 and the connected transceiver into a sleep/standby mode, some additions to the CAN bus library from Seeed-Studio are necessary. You can find these here: [https://github.com/kaixxx/CAN_BUS_Shield](https://github.com/kaixxx/CAN_BUS_Shield)
## Wiring
The transceiver goes into sleep/standby mode if the Rs pin is pulled high. In normal operation, this pin must be pulled to ground via a resistor (10k – 100k). On the promini-CAN board, Rs is connected to the RX0Bf pin of the MCP2515 CAN interface. This pin can be configured as a digital output to control the status of the transceiver. You can also connect the Rs pin to a digital output of the Arduino and control it this way.

Note: The standby function of the transceiver is only tested with MCP2551. It should also work with the PCA82C25 which has the same pinout. Unfortunately, the TJA1050 used on the cheap (blue/yellow) modules from china does not have a sleep mode. 
## Settings
You have to initialize the ASB_CAN object and attach it to an aSysBus bus interface before you configure any of the following options!
### byte ASB_CAN :: setAutoSleep(bool doSleep, long keepAwakeTime = 200)
If enabled, the controller is automatically put to sleep between sending/receiving. 
"keepAwakeTime" controls how long the controller will stay awake after the last bus activity to wait for the next message (default: 200ms). Note that the MCU will not be put to sleep automatically.
### void ASB_CAN :: setSleepWakeup(bool doWakeup)
If enabled, the controller will wake up on incoming messages. Set this to false to turn it into a send only node. Note however, that the node will no longer respond to ping or other housekeeping messages. 			
### void ASB_CAN :: setTransceiverStandbyPin(bool isMCP2515pin, int pin)
Set to which pin Rs of the transceiver is connected to. This can be any free pin of the Arduino (isMCP2515pin = false) or the pins MCP_RX0BF or MCP_RX1BF of the MCP2515 (isMCP2515pin = true). If pin is -1, the transceiver will never go into sleep mode.
### void ASB_CAN :: setSendWakeup(bool doSendWakeup, unsigned int wakeupWaitTime = 100)
If enabled, the controller will send a special wakeup message (Command ASB_CMD_WAKE) before each normal message. There will be a delay (defined by wakeupWaitTime) between the two messages to ensure that the receiving node is ready (default: 100ms). Note: this delay must be significantly shorter than the keepAwakeTime of the receiving node or the message will be lost.
### void ASB_CAN :: setFilterDuplicates(bool enabled)
If enabled, duplicate messages that arrive within a small time frame (default: 20ms) are ignored. Duplicate messages are likely in a network where most nodes are sleeping. When the MCP2515 wakes up it enters LISTENONLY mode and does not send ACKs, so the transmitter will retransmit the same message a few times until at least one other node on the net is fully woken up. You can change the timeout by editing DUPLICATE_TIMEOUT in asb_can.h.           
## Functions
### byte ASB_CAN ::sleep()
Put the CAN controller (and transceiver, if configured) manually into sleep mode.
### byte ASB_CAN :: wake()
Wake the CAN controller (and transceiver) manually from sleep mode.			
### bool ASB_CAN :: isSleeping()
Check if MCP2515 is sleeping. This can be used in the main program loop to put the MCU into sleep accordingly. It can be woken by an interrupt on the CAN interrupt pin. 