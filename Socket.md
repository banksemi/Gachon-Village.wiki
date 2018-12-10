<h1>Protocol</h1>

Specification: JSON [(Newtonsoft.Json Library)](/JamesNK/Newtonsoft.Json)

<h3>Send Message (JObject -> String)</h3>
<pre>String Message = JsonConvert.SerializeObject(jObject);</pre>

or

<pre>String Message = jObject.ToString()</pre>

But results are different. ToString() insert tab and newline for readability.
<h3>Receive Message (String -> JObject)</h3>
<pre>JObject json = JObject.Parse("{message: 123}");</pre>
