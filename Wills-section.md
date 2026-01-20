Mostly train of thought notes from Will's obsidian page about Chirp

## Strategy
The Radar Pipeline is broken somewhere and is giving inaccurate values. To debug this we can build an experiment where a person, relatively in the clear (that being in a space with relatively little other objects) will walk toward the radar. From that we will capture: multiple sets of raw samples, 

---
## Setup
### Base Station Setup

### Hardware Setup
Get a 5V barrel to power the AWR2243 and DCA1000 (AWR will power DCA through the ribbon cable if Radar_5V_IN switch is flipped)
### Jetson Node setup
The Path to demo:
1. Get and flash the base Jetson image onto micro sd card with Balena Etcher
2. Install the ftdi driver
	1. `wget https://ftdichip.com/wp-content/uploads/2025/03/libftd2xx-linux-arm-v8-1.4.33.tgz`  
		`tar -xf libftd2xx-linux-arm-v8-1.4.33.tgz` 
		`cd linux-arm-v8/`  
		`sudo cp libftd2xx.* /usr/local/lib/`  
		`chmod 0755 /usr/local/lib/libftd2xx.so.1.4.33`  
		`ln -sf /usr/local/lib/libftd2xx.so.1.4.33 /usr/local/lib/libftd2xx.so`  
		`cp ftd2xx.h /usr/local/include/`  
		`cp WinTypes.h /usr/local/include/`  
		`ldconfig -v`
	2. add ftdi udev rule?
3. Install libfftw3-dev libopencv-dev libeigen3-dev libfmt-dev
4. setup ip address to 192.168.33.30/24
5. clone [Chirp](https://github.com/oviyaseeniraj/Chirp)
6. Have SOP 0 connected and the rest disconnected, otherwise will probably run into issues with LVDS_PATH_ERR
7. Clone https://github.com/Percept-2023-24/Multi-Node-App/tree/main on server and node
8. On Server run https://github.com/Percept-2023-24/Multi-Node-App/blob/main/visualizer.py and https://github.com/Percept-2023-24/Multi-Node-App/blob/main/tcp_server.cpp
9. On node https://github.com/Percept-2023-24/Multi-Node-App/blob/main/RadarPipeline/test/non_thread/test_mod.cpp
	1. 
> see https://docs.google.com/presentation/d/1UaWcHtajDSrhs7zxG41n8A9n81PPR4p1WsqiiAnTHE4/edit?slide=id.g272a36cfb53_1_35#slide=id.g272a36cfb53_1_35

Some Helpfuls
1. setup avahi-daemon for mDNS so you don't have to look for the ip address every time (in theory). Current name scheme is chirp_patrick.local (replace patrick with name of node)
2. Note that the nodes won't automatically connect to the network without it being enabled in networkManager (use nmtui)

---
# Script
```
~/Documents/JetsonHardwareSetup/setup_radar/build/setup_radar
---
./DCA1000EVM_CLI_Control fpga DCAconfig.json 
./DCA1000EVM_CLI_Control record DCAconfig.json
#may need a -q if the display cannot be opened
./DCA1000EVM_CLI_Control start_record DCAconfig.json
---
<test program>
---
//./DCA1000EVM_CLI_Control query_status DCAconfig.json
./DCA1000EVM_CLI_Control stop_record DCAconfig.json
./DCA1000EVM_CLI_Control reset_fpga DCAconfig.json

```


---
# Clock Synchronization Notes
Use Sockets to transfer data to and from 

---
# Auto-Calibration Notes

---
# Software Notes
## DCA Utility

## AWR2243 Firmware
[[mmWave-Radar-Interface-Control.pdf|Commands]](supposedly)

## Radar Data Path Notes
The ethernet is accessed through a socket which reads in a stream of uint16_t s for each frame.
* How is the start of a frame marked?? or does that not matter for TCP or whatever since it's a negotiated data stream so we will always catch the start of the packet
	* This seems to be how they calculate the end of frame, just by checking that they've read the correct number of bytes (`packets_read * BYTES_IN_PACKET`)
There's an example in `Node/test/data/adc_data/out_DAQ.txt`

https://docs.google.com/document/d/1FUP0_juy2497NGF3Xm49J2QSsHs8w5O7pdjHiwZG5vI/edit?tab=t.0

The format the stream is in is: 
\[Chirp_0, Chirp_1, ... , Chirp_63]
Chirp: \[Tx,Tx,Tx]
Tx: \[Sample, Sample, ..., Sample]

RX_0_I RX_1_I RX_2_I RX_3_I
RX_0_Q RX_1_Q RX_2_Q RX_3_Q

Sample: \[IQ, IQ, IQ]
IQ: \[RX]
[[MIMO FMCW Radar Data Path]]

	---
## Stream of Consciousness 
2 5V supplies required. One for the jetson and one for the two radar boards. The AWR2243 seemingly can be used to power the DCA1000EVM through the HD connector which is SPI? actually Cameral Serial Interface 2?

DCA1000EVM is a FPGA used to stream data to a computer through ethernet, seemingly raw data. Might just be a CSI to ethernet + buffer.
Current configuration is SW defined
![[Pasted image 20251002091601.png]]

The image that is provided was corrupted and the google drive one also seems to be wrong in some sense since I can't flash it properly (trying resulted an over 1 hour flash time with a failure during validation using Balena Etcher)

Working to confirm functionality of Radar parts, setting up and pinging the default address doesn't prompt a response from the DCA

Trying the FTDI, the device seems to show up as
`Bus 001 Device 010: ID 0451:fd03 Texas Instruments, Inc. AR-DevPack-EVM-012`

Check that nodes are in SOP4

Range is accurate, angle is a lil inaccurate at the edges (look at more angle estimation algos)

Bottleneck for speed is DAQ

documented_implementation.cpp in https://drive.google.com/drive/u/1/folders/13P1LF6i5vDmtVDhgmJC-8lhJ2aQ_-nEB

AWR TI board, function/command to start data acq 
UDP 

The series of events
![[Pasted image 20251101232524.png]] 

Car Spec: Range resolution: 0.5 m, Doppler resolution: 0.5 m/s 

People Spec: Range resolution: 0.05 m, Doppler resolution: 0.25 m/s

Range is determined by max sampling rate, 20MHz

CFAR dynamically decides SNR

max range: 18

## The Idea

The base starting state puts us in a state where we can get something like a radar cloud. The desired end goal is a system which has a fusion center and nodes, where the fusion center can orchestrate commands through the internet to each of the nodes. It will start by sending out an initialization command which includes the following sequence: a time synchronization request, where every node either then synchronizes to a master node or the fusion center; a synced data collection request, where every node collects data in set intervals 
## Road to MVP
We need to get to some data that can be used in real time. I need to understand how the ethernet pipeline works so I can then turn them into a radar cube. Does look like it's just a bunch of frames stacked on to each other. 

**Questions**:
* Can socket programming accept multiple connections
	* If so how can we address each node individually and how can we broadcast
* 

---

# List of Issues

| Symptom                                                                                                                             | Cause                                                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Trying to run stop, click, and demo script results in a LVDS_PATH_ERROR and no OpenCV visualizer frame popping up                   | SOP in mode other than 4, represents that fact that                                                                                  |
| Time sync errors (Crony overrides default NTP servers, is it possible to try and get it to use a backup)                            | `systemd-timesyncd` not started                                                                                                      |
| setup_radar returns `device map 1 : sop 4 mode failed with error -1`                                                                | This indicates a failed FT_Open call<br>might need sudo, check the ACM perms<br>also might be incorrect udev rules allowing just one |
| DCA1000EVM_CLI_Control returns<br>```ConfigureRFDCCard_Fpga(): UDP recvfrom failed : 11<br>FPGA Configuration :<br>OS error - -2``` | check ip<br>might need sudo<br>might just need a reset                                                                               |
| stop the already process                                                                                                            |                                                                                                                                      |
|                                                                                                                                     |                                                                                                                                      |

