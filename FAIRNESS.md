# 1. TCP Fairness
Congestion control mechanisms for new network transmission protocols or peer-to-peer applications must interact well with TCP. TCP fairness requires that a new protocol receive a no larger share of the network than a comparable TCP flow. This is important as TCP is the dominant transport protocol on the Internet, and if new protocols acquire unfair capacity they tend to cause problems such as congestion collapse. This was the case with the first versions of RealMedia's streaming protocol: it was based on UDP and was widely blocked at organizational firewalls until a TCP-based version was developed. TCP throughput unfairness over WiFi is a critical problem and needs further investigations.

# 2. Fairness measure
Fairness measures or metrics are used in network engineering to determine whether users or applications are receiving a fair share of system resources. There are several mathematical and conceptual definitions of fairness.

We used Jain's fairness index to measure the fairness of the topology

![jains fairness index](https://images.slideplayer.com/16/5001862/slides/slide_20.jpg)

credits: https://en.wikipedia.org/wiki/Fairness_measure

Here xi is the throughput for each connection

In our case we are dealing with 20 connections

# 3. Throughput for the topology

Average throughput for the topology flows: 1.19 Mbps

Aggregate user-level throughput for flows through Bottleneck: 23.794 Mbps

The throughput for each of the 20 connections is as follows:

Connection number 0:  1.01939 Mbps

Connection number 1:  1.2279 Mbps

Connection number 2:  1.19315 Mbps

Connection number 3:  1.06573 Mbps

Connection number 4:  1.25107 Mbps

Connection number 5:  1.30899 Mbps

Connection number 6:  1.32058 Mbps

Connection number 7:  1.45958 Mbps

Connection number 8:  0.544448 Mbps

Connection number 9:  1.32058 Mbps

Connection number 10: 1.59859 Mbps

Connection number 11: 1.30899 Mbps

Connection number 12: 1.58701 Mbps

Connection number 13: 1.25107 Mbps

Connection number 14: 1.25107 Mbps

Connection number 15: 1.25107 Mbps

Connection number 16: 1.23949 Mbps

Connection number 17: 0.822464 Mbps

Connection number 18: 0.996224 Mbps

Connection number 19: 0.776128 Mbps

# 4. Fairness calculated

The fairness we got for the bottleneck topology simulation with TCP BBR is **0.859**

The fairness we got for the bottleneck topology simulation with TCPNewReno is **0.957** 

## To run the code

use this command to run with TCPBbr 

`/waf --run scratch/TCPBbr-fairness.cc `

use this command to run TCPNewReno 

`./waf --run "scratch/TCPBbr-fairness --tcpTypeId=TcpNewReno"`