# TCP - Transmission Control Protocol

### TCP and IP addresses work together, but what's the difference and how do they work together?  

* The IP handles the data packets being sent from source to destination by way of managing the "address" and "forward" aspects.
* TCP is what handles the reliability of the transmission of what the IP is managing.

### To break down TCP further...

* Transmission of data happens in layers.  Each layer complimenting the others (via protocols).  These layers can be referred to as a, "protocol stack".
* Example of TCP and IP working together in a protocol stack:  Lets say you want to watch cat videos on the internet.  You access your favorite cat video webpage via HTTP protocol, which renders the HTML of the page.  TCP will control the transmission of the data packet.  The IP connects the network (internet), and your WiFi transmits data to the local network.

### What does reliable data transmission mean?

* Data packets reach their destination.
* No delays.
* Data packets are reassembled in order.

### How does TCP work?

* Data packets are labeled by TCP using numbers.
* Deadlines are set on data packets reaching their destination via timeout.  
* When a data packet is received, an acknowledgement is made to notify the "sending device".
* So, putting the above points together:  If a deadline is not met (timeout is exceeded), an acknowledgment is not received and so the source will send another copy of the data packet that was lost or delayed.  If a data packet is "out-of-order" it is not acknowledged.  This guides the TCP to assemble data packets in order within a set timeframe.

### Does TCP have an address system like IP?

No, because TCP only uses numbers from the device where it's working on where to send and receive data packets for a particular service, it doesn't need an address system.  These numbers can be referred to as ports.  For example, web browsers use port 80 for TCP, port 25 is used for email, so putting it altogether with an IP address and a service, you might see something like:  192.168.66.5:**80**