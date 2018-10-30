# Basic Algorithm

This can be implemented in two versions.
But the basic principle is the same.

1. The client sends a request to the server to send a specific file included metadata.
2. The server validates the request and generates a unique key(primary key) for the file.
3. The server sends the unique key to the client.
4. Clients transfer files in two ways by using unique key.
>One uses the HTTP protocol and the other uses the basic socket communication.
5. Once the server has received all data successfully, sends a success message.