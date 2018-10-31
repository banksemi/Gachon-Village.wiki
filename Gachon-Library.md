# Introduction
The Gachon Library provides **easy access to the information** of Gachon WebSite.

This library allows developers **to easily implement project in relation to Gachon** university.

Most functions/variables are described in code, and wiki shows **some simple examples**.
***
## GachonUser Class
### New User Object (using login)
<pre>GachonUser user = new GachonUser("id","password");</pre>
When a new object is created, a new Lecture Object (included Eclass Site, and Cyber Campus) is created.

If a course has already been created, no New Lecture Object will be created.

**You have to execute <code> Logout() </code> or <code> Dispose() </code> to delete the object.**

### Get Personal Information
This function reads information from web pages only the first time, and then provides cached data.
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

***

## GachonClass Class (Course)
### New Course
In most cases, when GachonUser is created, it created together.

Course cannot be registered in duplicate for any reason. (Duplicate Exception)

So, If you want using same course object, Use <code>GachonObjects.AllClass["key"]</code>
<pre>
// Create Class (Year: 2018, Course_ID: 09970, SECTION: 002)
GachonClass gc = new GachonClass("Computer Network & programming","201809970002");
</pre>

### Connect Other Site(EClass, Cyber Campus, Cafe)
For example, if you connect a Gachon Cafe to a network lecture, you can write:
<pre>
GachonCafe gachonCafe = new GachonCafe("135687");
GachonObjects.AllClass["201809970002"].CombineSite(gachonCafe);
</pre>

### Manually Reading New Post of site
If you need to update the site immediately, you can use the following function.

At this point, select one of the students taking the course randomly and use that session to view the most recent posts.
<pre>
GachonObjects.AllClass["201809970002"].CheckNewPost();
</pre>

### Automatically Read New Post of site
If you set a few variables, they automatically create and operate threads within a program.
<pre>
GachonClass.AutoCrawlingDelay = 10; // 10 seconds
GachonClass.StartAutoCrawling = true;
</pre>

### Get All Course List
<pre>
foreach (GachonClass gc in GachonObjects.AllClass.Values)
{
    Console.WriteLine(gc.ToString());
}
</pre>