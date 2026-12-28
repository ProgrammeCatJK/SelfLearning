# Network

## Internet
- An interconnection of different computer networks
- an infra that provides to networked applications
## Packet
- data will be split into smaller sizes to transmit

## Communication links
- Fiber
- Copper
- Radio
- Statellite
- **Bandwidth(Performance matrix)**

## IoT (Internet of Things) 
- Connect everything on the internet
    - Proactive rather than reactive

## ISP
- NBN
- Optus
- Telstra
- etc

## Protocols 
- HTTP
- TCP
- IP
- Wifi
- 5G
- Ethernet

Transport layer protocols (TCP)
Request --> Response --> Get --> feedback



## Internet standards(Commity)
- RFC
- IETF

## Host and devices
# Network core
how do they connect in the internet

DSL --> 20mbps

Fiber to the home/premise
FTTP
FTTNC --> Copper wire
HFC cable --> Share amount neighbour 
Fixed wireless

5Ghz --> Bw higher, less power
2.4Ghz --> Bw lower, more power

What is an edge router? 

router: from source to destination
deciding which route to go depending the traffic

circuit switching vs packet switching
packet switching:
hosts break application layter messages into packets
what is packets meaning: application-layers messages

Circuit switching:
FDM and TDM
Frequency Division Multiplexing
- optical, electromagnetic frequencyies divided into narrow bands
each call allocatred its own band, can transmit at max rate of that band

Time Division Multiplexing
- time divdied into slot
- able to transmit the max rate of frequency band in its duration 

what does **frequency** affects? 
the speed of data transmit?
speed, capacity and delay

not feasible
tends to be bery bursty --> Multiple webpage
dedicated circuit cannot be used or shared in period of silence

fixed data rate

 packet switching
 sent in chunks
 header + payload
 1. internet address
 2. age (TTL)
 3. checksum to protect header

forward the packet base on the header

fowarding 
move arriving packets from router's input link to appropriate router output link

does not need to wait for the entire packet before switching
wut if number 2 arrive before number 1, need sorting there will be a number

Everyone can share

data is more than capacity what happened?
1. compress the data --> Data lost
2. packet switching
    - merge them together
    - but longer time
    - not everything arriving at different time

What if it is overloaded?
Queuing buffer wait for its turn to go to the band

transient Overload

buffer overload --> Packet loss

how to deal with that? 

