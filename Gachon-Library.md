# Introduction
The Gachon Library provides **easy access to the information** of Gachon WebSite.

This library allows developers **to easily implement project in relation to Gachon** university.

Most functions/variables are described in code, and wiki shows **some simple examples**.
***
## GachonUser Class
### New User Object (using login)
<pre>GachonUser user = GachonUser.GetObject("id","password");</pre>
When a new object is created, a new Lecture Object (included Eclass Site, and Cyber Campus) is created.<br>
if it has an ID that has already been logged in, returns an already created object. <br>
If the password is incorrect, null is returned.<br>
If a course has already been created, no New Lecture Object will be created. 

**You have to execute <code> Logout() </code> or <code> Dispose() </code> to delete the object.**

The beginning of the Gacheon Library is GachonUser.GetObject, When this function is first called, it called the Gachon Initialization function.
In this function, (Database) Create GachonClass and GachonSite objects by referring to the Course table.

### Get Personal Information
If the field is empty, such as Name and E-mail, call up the relevant information from the account table.
If there is no information in the account table, update the user information and save it to the database the Gachon web site 
<pre>
Console.WriteLine("ID : " + user.ID);
Console.WriteLine("Name : " + user.Name);
Console.WriteLine("Email : " + user.Email);
Console.WriteLine("Department : " + user.Department);
Console.WriteLine("Phone : " + user.Phone);
</pre>

### Get Taking Course List
If you have successfully logged in to Gachon University's homepage and Cyber Campus's homepage, Verify that the ID exists in the database.
If it does not exist, read information on the subject that the student is taking through the web page.
Therefore, we can check the subjects they are taking through: 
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
The server initializes at first.
- Bring up classes stored in the database.
- Connect the Eclass, Cyber Campus, and Gachon Cafe associated with the stored lecture.
- Connecting the Naver Cafe Site of Software Studies Students

If there are other classes or sites on the server that do not exist, perform the tasks in the following ways:

### New Course
In most cases, when GachonUser is created, it created together.

Course cannot be registered in duplicate for any reason. (Duplicate Exception)

So, If you want using same course object, Use <code>GachonObjects.AllClass["key"]</code>
<pre>
// Create Class (Year: 2018, Course_ID: 09970, SECTION: 002)
// And Key exists to match specification(201809970002), and Not insert it in database.

GachonClass gc = GachonClass.GetObject("Computer Network & programming", "201809970002", true, false);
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