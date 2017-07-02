## Issues with connectivity

+ After setting up the AP and the clients next step is to check whether the configured network is able to communicate with each other or not. However say we ping from the client to the AP and receive the message

`Destination Host Unreachable`

then it implies the ping request from the client cannot find its route to the destination host.Following might be the reasons for this:

+ Actually when the packet is transmitted it first reaches the default gateway and thereafter it reaches the remote gateway.This remote gateway does not have any route to the destination host listed in it(*i.e* the IP address of the desired host in its routing table) and hence the above message is displayed.

+ The destination host might be down.

+ The packet reaches the destination network but fails to find the the path to the destination host.



+ 