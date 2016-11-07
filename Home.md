********# Welcome to the itb_cloudstream wiki!  

https://cloud.githubusercontent.com/assets/23188282/20056791/efec297e-a4df-11e6-8511-2772d9170f0f.PNG  

The high-level system architecture shown in Figure 1 is composed of the following elements:   
* Monitoring interface: This taps into the network nodes and gathers data and statistics about the VoIP call by calculating the iMOS at each probe point. This is a critical innovation in the proposed product and enables close scrutiny of the call quality as it passes through the network, thereby identifying bottleneck links rather than simply looking at the end-to-end call quality. This capability is not available in current commercial VoIP monitoring tools.  
* MATE: Gathers and aggregates the statistics from all monitoring interfaces. This engine correlates the iMOS statistics on a per-call basis and performs global analysis of the VoIP system. The output of the MATE analysis is a recommended set of actions for the SDN controller. 
* SDN Controller: The SDN Controller takes the statistics and recommendations from the MATE engine and maps it to the SDN intelligence logic, which contains the business policy rules for the system. Based on this mapping, the controller may decide to actuate or reconfigure the system by doing some resource allocation or call admission control for example.

## System Architecture  
![systemarchitecture](https://cloud.githubusercontent.com/assets/23188282/20054689/e834b084-a4d5-11e6-84ab-eaf724114547.PNG)  

                                               **Figure 1**

