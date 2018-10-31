# Introduction
The Gachon Library provides easy access to the information of Gachon WebSite.

This library allows developers to easily implement project in relation to Gachon university.

# Provided Function
### New User Object (using login)
<pre>GachonUser user = new GachonUser("id","password");</pre>
When a new object is created, a new Lecture Object (included Eclass Site, and Cyber Campus) is created.

If a course has already been created, no New Lecture Object will be created.

**You have to execute Logout() or Dispose() to delete the object.**

### Get Personal Information
<pre>
Console.WriteLine("Name : " + user.Name);
Console.WriteLine("Phone : " + user.Phone);
</pre>