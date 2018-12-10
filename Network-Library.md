# Introduction
This library is a network library available in a simple way. This allows you to easily open a server that uses JSON packets and send and receive files.


The ESocket class is short for EasySocket!


***
# Typical Packet Transport Server

### Start the server

You need to run the Server class as follows and associate the function for each event.
<br>
The port for packet communication can be set to the desired port, but the port for file transfer is fixed to <code>8282</code>.

<pre>
Server server = new Server(int port);
server.Connect += Server_Connect;
server.Receive += Server_Receive;
server.Exit += Server_Exit;

private static void Server_Receive(ESocket socket, JObject Message)
{
    Console.WriteLine(socket.GetHashCode() + " : " + Message["test"]);
}

private static void Server_Exit(ESocket socket)
{
    Console.WriteLine(socket.GetHashCode() + " exit");
}

private static void Server_Connect(ESocket socket)
{
    Console.WriteLine(socket.GetHashCode() + " connected");
}
</pre>

### Client Connections

The client enters the server's IP and port, and associates the function for each event.

<pre>
Client server = new Client("127.0.0.1",10001);
server.Connect += Server_Connect;
server.Receive += Server_Receive;
server.Exit += Server_Exit;
server.Start();
private static void Server_Receive(ESocket socket, JObject Message)
{
    Console.WriteLine(socket.GetHashCode() + " : " + Message);
}

private static void Server_Exit(ESocket socket)
{
    Console.WriteLine(socket.GetHashCode() + " exit");
}

private static void Server_Connect(ESocket socket)
{
    Console.WriteLine(socket.GetHashCode() + " connected");
}
</pre>

***

# Additional settings for file communication

Basically, in order to transfer a file, the metadata must be sent to the opponent and the opponent must grant the request.

**This library generates additional sockets for file transfers due to the following problems:**
- You can not send or receive other packets while sending a file.
- Since existing sockets communicate with strings, they must communicate with **Base64**, but there is considerable overhead.

## File upload (client -> server)

### Client request

The client creates the NClientFile class as follows and asks the server to transfer it.

<pre>
// Please refer to the example above for server connection.
NetworkFile file = new NClientFile(server, "file path");

// Message to request with file
JObject json = new JObject();
json["message"] = "I want to upload it to the server."
server.SendFile(json, file);
</pre>

### Accept server

Implement an event for a file transfer request as follows:<br>
Here you can see the metadata of the file and decide whether to grant it.

connect file event
<pre>
// Initial setting
Server server = new Server(10001);
server.FileInfoReceive += Server_FileInfoReceive;
private static void Server_FileInfoReceive(ESocket socket, JObject Message, NetworkFile file)
{
    // Check File Size And Message 
    Console.WriteLine(file.FileName + " : " + file.FileSize);
    if (file.FileSize < 1024 * 1024) // 1MB 
        file.Accept("enter server file path for store"); // path example : ./1313123123.dat
}
</pre>

### Events for files

The NetworkFile class implements the following events for the user:<br>
- **Start**: Occurs when you start transferring files to the opponent.
- **Success**: Occurs when the file was successfully sent.
- **Process** : Called at regular intervals while a file is being transferred (You can value of Finish Byte and File Size)
- **Error**: Occurs when there is an error sending the file.
- **End**: Occurs when the file transfer socket is closed, whether successful or not.

Examples

<pre>
NetworkFile file;
file.End += delegate (NetworkFile file5)
{
    Console.WriteLine("end");
};
file.Process += delegate (NetworkFile file5)
{
    Console.WriteLine("Now : " + ((double)file5.FinishByte / (double)file5.FileSize));
};

</pre>

