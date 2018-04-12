# Network   Communication
  In computer world the network communication is  the basic fundamental backbone for  communication.  There are very big network communication   happens thorough  homo genius or heterogeneous topologies. we we  would discuss  the fundamentals on top of which  the network communication happens.  on a  very   basic note the  network communication happens by client server model where in  there are clients which communicates with server. Client is suppose to request a serveice from server and server has to respond back to client request. in the same process client must know whos is server and what is the service its asking for . Server just need to know if the service  is  running on it and can it responde back with the facility the service provides. the whole communcation happens through  a basic concept of  called socket. A Socket  is generally  means some form of source which can act like a pipe connecting multiple channel . dockets could be logical or physical. we will discuss  logical communication.
## socket communication:
![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/webcommunication-step1.png)
* so what does the  client socket carry to  communicate with server. client  socket  carries a packet which includes its own identification address ,service it wants to access the protocol  it will follow to communicate(tcp or udp) , a unique port number on which it wants to communicate, server address.


## TCP/IP traffic Communication

 ![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/webcommunication-step2.png)
### The above diagram is explains how   a generic basic communication  happens between a client and server
 1.  Tcp stands for transmission control protocol and is a most reliable format of protocol because it ensures that the  communication packets has been delivered or undelivered with acknowledgements so that in case  communication is  drop the underlying reties can take place
1.   UDP  stands for user datagram protocol , this is known to be faster protocol. its not that reliable but as packet size is smaller so predicted chances of packet loss is less. 
1.   IP:  stands for internet protocol . This protocol actually  establishes the real  logical client server binding through  unique call.
1.   
1.   There are lot of other protocols tcp/Ip is known to be base  protocol  for  majority of them let see how the communication happen through tcp/ip .
  
  ### Client Side
  * Any client application on  a  operating system makes call to server to serve through  particular service.
  * The call is handled by the  network system calls of  client  operating system .
  * The client operating system  prepares with  the request using  application layering implementation by preparing  , presentation,session management.
  * Once the preparation is done it calls the transport layer implementation to add some header consisting information  to check/prepare the transmission level rules, like security standard, reliability of packet 
  * After this it calls the IP layer to add some header consisting information  to assign client ip,server ip , port it needs to call because at server level , a service is distinguished by a unique port and service name.
  * After this it send  the encapsulated packet to  data link layer  to add some header consisting information for operating system  to   detects the physical network card by a address called MAC address and checks if it has been assigned a logical address called IP Address. 
  * After IP vs MAC detection has been completed ,the packet consisting  client ipaddress,server ipadddress, server port,servicename is transferred in form of 0,1 binary data.
  *  The packet travel through the client internal network and reaches to internal gateway which works as mediator between local lan and internet WAN. the gateway  has capabilities to  detect and make packet travel through Shortest path  and reach the  the server gatheway.
  
 ### Server Side
  * The packet reaches through server network gateway if there is no restriction then it travels to  server internal network and reaches to the network card of server. once  the handshaking happens the request packet enter the server system
  *   On the server end  at each layer the  headers gets extracted 
  *   On  the server  data link layer it checks  the packet is meant for it or not if extracts and sends it to upper ip layer.
  *   IP layer checks if the packet destination address is same as its own, if so it extrat ip headers and sends rhe packaet to  upper layer
  * transport layer extracts the header  and  send it to  application layer for serving the  request.  Application tier checkes id process is up, respective port number  and responds back  same way..
 ![](https://github.com/mahuadasgupta/azuretrainingdocs/blob/master/images/webcommunication-step3.png)
 