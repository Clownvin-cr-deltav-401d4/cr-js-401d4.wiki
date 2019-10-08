Transmission Control Protocol is the standard for how to create and maintain network conversations for exchanging data. 
Internet Protocol defines how computers send packets to each other.
For example, to send a file the TCP layer will split the file into multiple packets (considering the file is probably larger than the size of a packet), numbers them, and then sends them individually for the IP layer for delivery.

TCP is connection oriented, which means that once a connection is established, the connection will continue until either party is finished sending messages. 