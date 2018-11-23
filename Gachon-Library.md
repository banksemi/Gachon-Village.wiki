# Introduction
The Gachon Library provides **easy access to the information** of Gachon WebSite.

This library allows developers **to easily implement project in relation to Gachon** university.

Most functions/variables are described in code, and wiki shows **some simple examples**.
***
## GachonUser Class
### New User Object (using login)
<pre>GachonUser user = GachonUser.GetObject("id","password");</pre>
When a new object is created, a new Lecture Object (included Eclass Site, and Cyber Campus) is created.
이미 로그인한적이 있는 아이디인 경우, 이미 만들어진 객체를 반환합니다. 패스워드가 틀리면 null이 반환됩니다.
If a course has already been created, no New Lecture Object will be created. 
<승화> 이 부분에 수강중인 과목을 어떤식으로 확인하고 추가하는지 설명 쓰기

**You have to execute <code> Logout() </code> or <code> Dispose() </code> to delete the object.**

추가로 가천 라이브러리의 시작은 GachonUser.GetObject이며, 이 함수가 처음 불렸을때는 가천 초기화 함수가 불립니다.
을 실행합니다. 이 함수에서는 (Database)Course 테이블을 참조하여 GachonClass, GachonSite 객체를 생성해둡니다.

### Get Personal Information
만약 Name,Email과 같이 필드가 비어있을경우 account 테이블에서 관련 정보를 불러옵니다. account 테이블에 정보가 없을경우 가천대 웹세이트를 통해 유저 정보를 새롭게 갱신하고 데이터베이스에 저장합니다.

<pre>
Console.WriteLine("ID : " + user.ID);
Console.WriteLine("Name : " + user.Name);
Console.WriteLine("Email : " + user.Email);
Console.WriteLine("Department : " + user.Department);
Console.WriteLine("Phone : " + user.Phone);
</pre>

### Get Taking Course List
가천대학교 홈페이지와 사이버캠퍼스 홈페이지 로그인을 성공했을 시, 데이터베이스에 해당 ID가 존재하는지 확인한다.
존재하지 않을 시 웹페이지를 통해 해당 학생이 수강하는 과목의 정보를 읽어온다.
따라서 다음을 통해서 유저가 수강하고 있는 과목을 알 수 있다.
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
서버는 처음에 초기화를 한다.
- 데이터베이스에 저장된 강의를 불러온다.
- 저장된 강의와 연결된 Eclass, Cyber campus, Gachon Cafe를 연결한다
- 소프트웨어학과 학생들의 naver cafe사이트

그 외의 서버에 존재하지 않는 새로운 강의, 사이트가 있을 경우 다음과 같은 방법으로 작업을 수행한다.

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