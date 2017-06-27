## Background

In this experiment we are trying to look into the asymmetric distribution of the traffic that exists between the uplink and downlink and how this ratio of uplink and downlink traffic evolves as the total traffic exceeds the total available bandwidth of the channel.
The inherent principle that gives rise to the above problem is the Half Duplex system which forms the basis of wireless transmission and the concept of queue at each station.

+ **Queue** : Since a common channel is being shared by all the stations and the Access Point, multiple stations are in a contention to send the frames to the Access Point.These packets when they arrive at the channel,get lined up in a queue( which uses FIFO principle) and are sent at the fraction of the bandwidth that has been alloted to them.However the thing that has to be kept in mind is that the rate of packet arrival should not exceed the data rate at which the data is being transmitted. Same thing applies for the Access Point end as well.
+ **Congestion** : A channel is said to be congested when the rate of packet arrival surpasses the allotted rate of data transmission. The queue which has a fixed capacity(we can intuitively say that actually the traffic has gone beyond the total bandwidth available) would no longer be able to fit in more data packets. Hence some data packets start getting dropped as well as the data packets already in the queue have to wait for a longer time,thus increasing the latency and dropping the data transmission rate.Thus once congestion comes into the picture this continuous increase in the packet arrival rate at the channel has inverse relation with data transmission rate.

*How is the above theory relevant to our experiment?*

j

