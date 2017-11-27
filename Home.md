Solis Miner 0.2
Summary
This is the wiki page for the CryptoSolis Solis miner version 0.2.
Hardware list
Part
Name
Quantity
Cost
Total
Chasis
SimpleXX-HD Stacker – 13 GPU(Modified)
1
$139.95
$139.95
Power Supply
Corsair AXi 1500 Watt Power Supply
2
$425.00
$850.00
Power Accessories
Exwin 24 Pin Secondary Dual PSU Power Adapter
1
$10.00
$10.00
Motherboard
Asus B250 Mining Expert
1
$136.92
$136.92
CPU
Intel Celeron G1840 Processor
1
$51.95
$51.95
RAM
Kingston HyperX FURY 4GB 1600MHz DDR3
1
$55.56
$55.56
HardDrive
SanDisk 120 GB SSD
1
$60.00
$60.00
GPUs
NVIDIA Gigabyte GeForce GTX 1060 6 GB
16
$300.00
$4,800.00
USB Risers
MintCell 6 pack
3
$45.95
$137.85
Surge protector
Belkin BE112230-08
1
$19.33
$19.33
Network Cable
25 ft Ethernet cable
1
$8.00
$8.00
Total


28


$6,269.56
Software list
EthOS
Crypto and coffee
Construction
Dimensions
Width(mm): 349.25
Length(mm): 812.8
Height(mm): 558.8
GPUs: 16
Hardware Assembly
Software Assembly
BIOS
Enter the BIOS(F7 repeatedly while booting) 
Select Advanced Setup -->System Agent (SA) Configuration --> DMI/OPI Configuration --> DMI MAX Link Speed ---> Set from 1st gen to Auto

OS Installation
Make sure that the SSD with EthOS is secured to the chassis and connected to the motherboard via SATA power and data cables.. 
Turn on the machine and make sure all cards are Green on the B250 Mining Expert PCIe slot state detection screen.

Wait for the EthOS home screen to show.
	
Remote.Conf
Type: sudo nano ~/remote.conf
Press Ctrl+x to exit. 
Press Y to save changes

Local.Conf
Type: sudo nano local.conf
Change the following settings
proxywallet 0x3b6c918248813da98d590f345dd3befd163da455
Double check the wallet address to make sure it was entered correctly.
GPU config:
AMD RX 580(75-100W power consumption)
maxgputemp 83
globalmem 2020
globalcore 1100
globalfan 90
Memory Voltage 0.9
Core Voltage 0.836
globalpowertune 5 
Autoreboot 5
NVIDIA 1060 6 GB(100-105W power consumption)
Globalminer ethminer
maxgputemp 83
globalmem 4900
globalcore 1400
globalfan 90
globalpowertune 5 
Autoreboot 5
NVIDIA 1070 8 GB(100-105W power consumption)
Globalminer ethminer
maxgputemp 83
globalmem 4514
globalcore 1518
globalfan 90
globalpowertune 5 
Autoreboot 5

NVIDIA 1080 6 GB
Globalminer ethminer
maxgputemp 83
globalmem ????
globalcore ????
globalfan ??
globalpowertune ?
Autoreboot 5

Press Ctrl+x to exit. 
Press Y to save changes
Reboot with r.

The miner is considered assembled and running when it is visible on the Lab Dashboard and the nano pool dashboard for 20 min.

Testing
In order to pass testing, the miner must run without issue for 72 hours.


Deployment to Production
