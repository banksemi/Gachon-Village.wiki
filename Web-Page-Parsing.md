<h1>Basic Algorithm</h1>

This feature was created using HttpWebRequest Class of '.Net'.

1. Client sends ID and password to the server.
2. The server sends the HTTP request to the Gachon University using this data. 
3. If login is successful, Server save the SESSIONID cookie value that was successfully login.
4. Server access university information by using SESSIONID cookie that was successfully login on schedule.

<h1>Matter</h1>

Don't store your ID/password in the database, and be careful about security.