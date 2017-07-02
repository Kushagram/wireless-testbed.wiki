## Issues with connectivity

+ After setting up the AP and the clients next step is to check whether the configured network is able to communicate with each other or not. However say we ping from the client to the AP and receive the message

`Destination Host Unreachable`

then it implies the ping request from the client cannot find its route to the destination host.Following might be the reasons for this:

+ Actually when the packet is transmitted it first reaches the default gateway and thereafter it reaches the remote gateway.This remote gateway does not have any route to the destination host listed in it(*i.e* the IP address of the desired host in its routing table) and hence the above message is displayed.

+ The destination host might be down.

+ The packet reaches the destination network but fails to find the the path to the destination host.

In a similar fashion I had set up one AP(which was opened up in two terminals) and one client. On the first erminal of AP I ran the following command:

`ifconfig wlan0 up`

`create_ap - c 1 -n wlan0 wireless1 secretpassword`

Thereafter on the second AP terminal I set up the IP address by running the following command:

`ifconfig wlan0 10.10.10.1`

Thereafter on the client's terminal I entered the following commands:

`wpa_passphrase wireless1 secretpassword > wpa.conf`

`wpa_supplicant -iwlan0 -cwpa.conf -B`

Now when I checked for the connectivity issue by pinging to node1-1 *i.e.* the Access Point:

`ping -c 1 10.10.10.1`

The output was:

```
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.

From 10.10.10.2 icmp_seq=1 Destination Host Unreachable

--- 10.10.10.1 ping statistics ---

1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

``` 