# Introduction
This library is a network library available in a simple way. This allows you to easily open a server that uses JSON packets and send and receive files.


The ESocket class is short for EasySocket!


***
## Typical Packet Transport Server

### Start the server

You need to run the Server class as follows and associate the function for each event.
<br>
The port for packet communication can be set to the desired port, but the port for file transfer is fixed to <code>8282</code>.

<pre></pre>

### Client Connections

The client enters the server's IP and port, and associates the function for each event.

<pre></pre>

## Additional settings for file communication

Basically, in order to transfer a file, the metadata must be sent to the opponent and the opponent must grant the request.

**This library generates additional sockets for file transfers due to the following problems:**
- You can not send or receive other packets while sending a file.
- Since existing sockets communicate with strings, they must communicate with **Base64**, but there is considerable overhead.


***

## File upload (client -> server)

### Client request

The client creates the NClientFile class as follows and asks the server to transfer it.

<pre>
</pre>

### Accept server

Implement an event for a file transfer request as follows:<br>
Here you can see the metadata of the file and decide whether to grant it.

<pre> </pre>

### Events for files

The NetworkFile class implements the following events for the user:<br>
- **Start**: Occurs when you start transferring files to the opponent.
- **Success**: Occurs when the file was successfully sent.
- **Error**: Occurs when there is an error sending the file.
- **End**: Occurs when the file transfer socket is closed, whether successful or not.

Examples

<pre> </pre>

