*This project has been created as part of the 42 curriculum by eel-kerc.*

## Description

NetPracice is a 42 networking project that simulate how device from a network communicate between them and with Internet.   
The main goal is to lean how routine table, IP address and network IP works between them through devices.

### Project Terms

- **TCP/IP adressing:**   
TCP (Transmission Control Protocol) / IP (Internet Protocol) is a layered networing framework that explain how data is communicated. The four layers are the following: Application, Transport, Internet, Network Access.   

- **Subnet Mask:**   
A subnet mask is a is a mask that when applied to an IP address return the IP address IP of the network. It is found by applying the bitwise AND operation to IP.

- **Default Gateway:**   
Default gateway is the next device the data should be transfered to when the ip address of the network is not specified into the routine table.

- **Routers/Switch:**   
A switch link multiple device into a same local network and allow them to communicate between them through MAC address.   
A router allow device from a network to communicate with other network with IP address.

- **OSI Layers:**   
OSI (Open System Interconnection) model is a reference model that describe the components of communication into seven layers that are in order: physical, data link, network, transport, session, presentation and applicatoin..

## Instructions

To run the project, you must download the net_practice.tgz.   
To open the .tar file, run 
```
tar -xf net_practice.1.10.tgz
```

Then to run the program, go to net_practice directory and run the executable with following commands.
```
cd net_practice/
./run.sh
```

## Resources

- [TCP/IP](https://www.geeksforgeeks.org/computer-networks/tcp-ip-model/)
- [Subnet Mask](https://en.wikipedia.org/wiki/Subnet)
- [OSI Layers](https://en.wikipedia.org/wiki/OSI_model)

### AI Usage

*AI was used to understand project terms on README.md.*
