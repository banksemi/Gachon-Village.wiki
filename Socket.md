<h1>Protocol</h1>

Specification: JSON [(Newtonsoft.Json Library)](/JamesNK/Newtonsoft.Json)

<h3>Send Message (JObject -> String)</h3>
<pre>String Message = JsonConvert.SerializeObject(jObject);</pre>

or

<pre>String Message = jObject.ToString()</pre>

But results are different. ToString() insert tab and newline for readability.
<h3>Receive Message (String -> JObject)</h3>
<pre>JObject json = JObject.Parse("{message: 123}");</pre>

<h1>Socket Encryption</h1>

<h4>Why are socket encryption required?</h4>

That's why we're mainly dealing with personal information, so it shouldn't be leaked to anyone else.

1. Server create RSA private key and public key and The public key is included in client.
2. When the server and client are connected, they perform Handshake.
> 1. The client make <code>new secret key</code> that client wants to use for socket communication.
> 2. The client send <code>the secret key</code> to server using RSA public key.
> 3. The server decrypts the secret message using the private key.
> 4. The server check <code>the secret key</code>  to ensure that it meets the rules.
> 5. If you are satisfied with rule, Server send a "success" message to the client.
> 6. Now, They communicate by using AES encryption using <code>the secret key</code> that they selected.