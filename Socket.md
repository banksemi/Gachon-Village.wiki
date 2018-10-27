<h1>Protocol</h1>

Specification: JSON [(Newtonsoft.Json Library)](/JamesNK/Newtonsoft.Json)

<h3>String -> JObject</h3>
<pre>String Message = JsonConvert.SerializeObject(jObject);</pre>

or

<pre>String Message = jObject.ToString()</pre>

But results are different. ToString() insert tab and newline for readability.
<h3>JObject -> String</h3>
<pre>JObject json = JObject.Parse("{message: 123}");</pre>

<h1>Socket Encryption</h1>

<h4>Why are socket encryption required?</h4>

That's why we're mainly dealing with personal information, so it shouldn't be leaked to anyone else.

Use RSA, AES