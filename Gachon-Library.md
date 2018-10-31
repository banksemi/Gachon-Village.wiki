# Introduction
The Gachon Library provides easy access to the information of Gachon WebSite.

This library allows developers to easily implement project in relation to Gachon university.

***

# Provided Function
## GachonUser Class
### New User Object (using login)
<pre>GachonUser user = new GachonUser("id","password");</pre>
When a new object is created, a new Lecture Object (included Eclass Site, and Cyber Campus) is created.

If a course has already been created, no New Lecture Object will be created.

**You have to execute Logout() or Dispose() to delete the object.**

### Get Personal Information
이 기능은 처음에만 웹페이지에서 정보를 읽어오고, 그 다음부터는 캐시된 데이터를 제공합니다.
<pre>
Console.WriteLine("ID : " + user.ID);
Console.WriteLine("Name : " + user.Name);
Console.WriteLine("Email : " + user.Email);
Console.WriteLine("Department : " + user.Department);
Console.WriteLine("Phone : " + user.Phone);
</pre>

### Get Taking Course List
<pre>
foreach (GachonClass gclass in user.Takes)
{
    Console.WriteLine(gclass.ToString());
}
</pre>
### Visit a page by using user's session
Even if session expires, It automatically creates a new login session and visits the page.
<pre>
HtmlDocument dom =  user.VisitPage("http://cafe.gachon.ac.kr/main/myhome.jsp?Forum_seq=140663");
Console.WriteLine(dom.Text);
</pre>
