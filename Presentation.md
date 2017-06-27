## Background

In this experiment we are trying to look into the asymmetric distribution of the traffic that exists between the uplink and downlink and how this ratio of uplink and downlink traffic evolves as the total traffic exceeds the total available bandwidth of the channel.
The inherent principle that gives rise to the above problem is the Half Duplex system which forms the basis of wireless transmission and the concept of queue at each station.

+ **Queue** : Since a common channel is being shared by all the stations and the Access Point, multiple stations are in a contention to send the frames to the Access Point.These packets when they arrive at the channel,get lined up in a queue( which uses FIFO principle) and are sent at the fraction of the bandwidth that has been alloted to them.However the thing that has to be kept in mind is that the rate of packet arrival should not exceed the data rate at which the data is being transmitted. Same thing applies for the Access Point end as well.
+ **Congestion** : A channel is said to be congested when the rate of packet arrival surpasses the allotted rate of data transmission. The queue which has a fixed buffer(we can intuitively say that actually the traffic has gone beyond the total bandwidth available) would no longer be able to fit in more data packets. Hence some data packets start getting dropped as well as the data packets already in the queue have to wait for a longer time,thus increasing the latency and dropping the data transmission rate.Thus once congestion comes into the picture this continuous increase in the packet arrival rate at the channel has inverse relation with data transmission rate.

**_How is the above theory relevant to our experiment?_**

In our experiment there are 3 clients and 1 Access Point.Initially the downlink to uplink ratio is 1:3 but as the packets/sec are continuously increased at both the client end and Access Point end, at one point the rate of arrival of packets at the Access Point end surpasses the rate at which it transmits the data.This leads to congestion on the Access Point side hence leading to an overall decrease in the rate of packet transmission(*i.e* the bandwidth alloted to the downlink end). Since the overall throughput of the channel remains constant,thus if bandwidth allotted to Access Point goes down the marked out portion is added to the uplink's allotted bandwidth. Hence even though there is a continuous increase in the rate at which the packets arrive at the uplink stations even then they don't run out of buffer because of their continuously increasing allotted bandwidth.This change in ratio becomes steady once the uplink to downlink ratio reaches close to 3:1, which is the same as we get from theoretical analysis.

**_Exploring where the unfairness lies in the above issue_**

Right now in the steady state the bandwidth alloted to each station is c/4(where c is the total bandwidth of the channel), due to the CSMA/CA protocol working behind the curtains.At the Access Point side this c/4 further gets distributed near about equally amongst the three flows. Hence approximately c/12 to each flow at the Access Point.This is where the unfairness lies, even though the Access Point is handling three flows still it gets allotted same share of the bandwidth allotted as the stations with one flow got.

**_What should be the scenario to eliminate this unfairness?_**

Ideally the bandwidth of the channel should be allotted in proportion to the number of flows rather than in proportion to the number of stations in contention for gaining the access.Hence in above case it should have been c/6 to each flow(since total number of flows is 6). Thus bandwidth allotted to each of the uplink station in the steady state would be c/6 and bandwidth allotted to the downlink station(Access Point) would be (3*c/6) *i.e* c/2. Now the station with more number of flows is getting more bandwidth which is what we ideally want.

## Run my Experiment

In this experiment, I used the sb4 testbed on ORBIT. To reserve time on this testbed, log in to http://geni.orbit-lab.org, click on "Control Panel", click on "Scheduler", click on the grid squares corresponding to the "sb4" testbed and the date/time you want, and submit your reservation request. You may then complete the experiment at the reserved time.

**Set up the testbed**

At your reserved  time,	SSH into 
`sb4.orbit-lab.org`.	

Load the `wifi-experiment.ndz` image onto the 8 nodes that you will use in your experiment-in my case:

`omf load -i  wifi-experiment.ndz -t node1-1.sb4.orbit-lab.org,node1-2.sb4.orbit-lab.org,node1-3.sb4.orbit-lab.org,node1-4.sb4.orbit-lab.org,node1-5.sb4.orbit-lab.org,node1-6.sb4.orbit-lab.org,node1-7.sb4.orbit-lab.org,node1-8.sb4.orbit-lab.org,node1-9.sb4.orbit-lab.org`

(Note that the command above is all one line, and there are no spaces between the commas and the node names.)

After this process is finished, turn your nodes on:

`omf tell -a on -t node1-1.sb4.orbit-lab.org,node1-2.sb4.orbit-lab.org,node1-3.sb4.orbit-lab.org,node1-4.sb4.orbit-lab.org,node1-5.sb4.orbit-lab.org,node1-6.sb4.orbit-lab.org,node1-7.sb4.orbit-lab.org,node1-8.sb4.orbit-lab.org,node1-9.sb4.orbit-lab.org`

In this experiment we have reserved 2 terminals for each of the nodes hence in all 8 terminals are there plus 1 terminal where the testbed was set up as per the above instructions.
Then open eight terminals, SSH into the sb4 testbed console with your GENI wireless username and keys, and SSH from there into each of the six nodes (using the username "root").

Next ssh into each of the nodes on two terminals each. For example to ssh into node 1-3 run the following commands in each of the two terminals that you want to assign as node1-3:

`ssh root@node1-3`

Similarly repeat for node1-4,node1-5,node1-6 as well.
