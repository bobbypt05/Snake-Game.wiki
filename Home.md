Welcome to the Snake-Game wiki!

Welcome to the Validating-the-TCP-LP-implementation-in-ns-3 wiki!

# Why is TCP-LP developed?
BitTorrent, an application to download and upload the file the from and to internet. Earlier when people used to download files using BitTorrent, many of them observed that while downloading or uploading the file Gmail, YouTube etc slows down.
After this it was found that BitTorrent utilizes all the bandwidth for downloading and uploading the file and it doesn't allow others to utilize the bandwidth. To avoid this a protocol called TCP-Low Priority was developed. According to this protocol (take the example of BitTorrent itself) while downloading the file if some other application(High Priority) wants to use the bandwidth, it will allow that application to utilize the bandwidth and if no one is there for bandwidth utilization , it will utilize the bandwidth(Low Priority). It is same as saying "You First".

# What is TCP-LP?
TCP Low Priority (TCP-LP), a distributed algorithm whose goal is to utilize only the excess network bandwidth as compared to the "fair share" of bandwidth targeted by TCP.

# How congestion is detected in TCP-LP?
TCP-LP uses only-way packet delay for congestion indication. The goal of TCP-LP is to provide low priority service in the
presence of TCP traffic. To achieve this goal, it is necessary for TCP-LP to infer congestion earlier than TCP. , TCP-LP and TCP implicitly coordinate in a distributed manner to provide the desired priority levels. 
### Delay Threshold
TCP-LP measures one-way packet delays and employs a simple delay threshold-based method for early inference of congestion.      
TCP-LP obtains samples of one-way packet delays using the TCP timestamp option. Each TCP packet carries two four-byte timestamp fields. A TCP-LP sender timestamps one of these fields with its current clock value when it sends a data packet. On the other side, the receiver echoes back this timestamp value and in addition timestamps the ACK packet with its own current time. In this way, the TCP-LP sender measures one-way packet delays. <br><br>
Formula for calculating the smoothed one way delay is given as follows:

![Smoothed One-Way Delay](https://github.com/crp987654321/Validating-the-TCP-LP-implementation-in-ns-3/blob/master/Images/emv.png)

Where,<br>
<i>d<sub>i</sub></i> is the one way delay of the packet with sequence number i.<br>
<i>sd<sub>i</sub></i> is the smoothed one-way delay.<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\gamma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\gamma" title="\gamma" /></a> is the delay smoothing parameter.
<br><br>

Whenever smoothed one-way delay exceeds a threshold within the range of the minimum and maximum delay, indication of congestion is inferred by a TCP-LP. <br>
![Smoothed One-Way Delay](https://github.com/crp987654321/Validating-the-TCP-LP-implementation-in-ns-3/blob/master/Images/cdectection.png)

where, <br>
<i>d<sub>min</sub></i> is minimum one-way packet delay.<br>
<i>d<sub>max</sub></i> is maximum one-way packet delay.<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\delta" title="\delta" /></a> is threshold parameter whith value between 0 and 1.







