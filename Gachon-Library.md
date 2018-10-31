# Introduction
The Gachon Library provides easy access to the information of Gachon WebSite.

This library allows developers to easily implement project in relation to Gachon university.

# Provide Function
### New User Object (using login)
<pre>GachonUser user = new GachonUser("id","password");</pre>
When a new object is created, a new Lecture Object (included Eclass Site, and Cyber Campus) is created.

If a course has already been created, no New Lecture Object will be created.

### Get Personal Information
