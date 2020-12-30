==JSP==

c: or d: 드라이브에 jsp_lecture 폴더생성
eclipse copy
jsp_workspace_lecure폴더생성 

new -> dynamic wep project -> webShop제목입력 -> Generate web.xml deployment descriptor 체크 -> finish

java resources -> 자바
webContent -> html


프로젝트 우클릭 -> Build path  ->configure build path   ->  라이브러리 -> add External JARs... -> 톰캣(lib폴더) ->servlet-api 선택

서블릿은 서버에 등록을 해줘야함
web.xml(프로젝트만들때 체크한것) ->  source(하단) -> -> servlet과 servlet-mapping 생성
servlet
servlet-name : mapping과 같게설정 (연결)
servlet-class : 경로설정

servlet-mapping


예시)<servlet>
  	<servlet-name>이름같게</servlet-name>      //이름같게설정
  	<servlet-class></servlet-class>                   //경로설정
    </servlet>
  	
    <servlet-mapping>
  	<servlet-name>이름같게</servlet-name>     //이름같게설정(연결)
  	<url-pattern></url-pattern>                     //    /보여질주소
    </servlet-mapping>


서버설정 : 톰캣8.5

https://gptjs409.github.io/java/2019/10/23/start-servlet.html  //(참고한 블로그)
https://mycool0905.github.io/web/java/servlet/jsp/2020/07/04/basic-of-servlet.html //(참고한 블로그)
https://park-story.tistory.com/31?category=806988 //(참고한 블로그)

서블릿
서버 쪽에서 실행 클라이언트의 요청에 따라 동적으로
서비스를 제공하는 자바 클래스
자바 프로그램과 다르게 독자적으로 실행 불가
톰캣과 같은 JSP/Servlet컨테이너에서 실행

Servlet과 ServeletConfig 인터페이스
GenericServlet 추상 클래스가 위 두 인터페이스의
추상 메소드를 구현 그리고 Generic Servlet을 다시
HttpServlet이 상속 받는다.


Servlet 인터페이스 : 
javax.servlet 패키지에 선언
Servlet관련 추상 메소드 선언
init( ),service( ),destroy( ),getServletInfo( ),getServletConfig( )를 선언


ServletConfig 인터페이스:
javax.servlet 패키지에 선언
Servlet기능 추상 메소드 선언
getInitParameter( ),getInitParameterNames( ),
getServletContext( ),getServletName( )이 선언


GenericServlet 인터페이스:
javax.servlet 패키지에 선언
상위 두 인터페이스를 구현하여 일반적인 서블릿 기능을 구현한 클래스
GenericServlet을 상속받아 구현한 사용자 서블릿은 사용되는 프로토콜에 따라
각각 service( )를 오버라이딩해서 구현한다.


HttpServlet클래스:
java.servlet.http패키지에 선언
GenericServlet을 상속 받아 HTTP프로토콜을 사용하는 웹브라우저에서 서블릿
기능을 수행한다
웹 브라우저 기반 서비스를 제공하는 서블릿을 만들 때 상속받아 사용
요청시 service( )가 호출 되면서 요청 방식에 따라 doGet( )이나 doPost( )가
차례대로 호출된다.


HttpServlet의 메소드 기능
protected doDelete(HttpServletRequest req,HttpServletResponse resp)
서블릿이 DELETE request를 수행하기 위해 service( )를 통해서 호출된다. 

protected doGet(HttpServletRequest req,HttpServletResponse resp)
서블릿이 GET request를 수행하기 위해 service( )를 통해서 호출된다. 

protected doHead(HttpServletRequest req,HttpServletResponse resp)
서블릿이 HEAD request를 수행하기 위해 service( )를 통해서 호출된다.

protected doPost(HttpServletRequest req,HttpServletResponse resp)
서블릿이 POST request를 수행하기 위해 service( )를 통해서 호출된다. 

표준 HTTP request를 public service( )에서 전달받아 doXXX( )메소드를 호출
public service(HttpServletRequest req,Http ServletResponse resp)
클라이언트의 request를 protected service( ) 에게 전달한다.


서블릿의 생명주기 메소드 
init( ) :초기화: 서블릿 요청시 처음 한번만 호출된다.
                  서블릿 생성시 초기화 작업을 주로 수행
doGet( ),doPost( ) :작업 수행: 서블릿 요청 시 매번 호출된다.
                                      실제로 클라이언트가 요청하는 작업을 수행한다.
destory( ) :종료: 서블릿이 기능 수행하고 메모리에서 소멸될 때 호출됨
                      서블릿의 마무리 작업을 주로 수행

do로 시작하는 메소드는 서블릿의 핵심 기능을 처리하므로 반드시 구현해야 한다.

이클립스에서 서블릿을 만들고 실행하는 과정
1. 사용자 정의 서블릿 클래스를 만든다.
2. 서블릿 생명주기 메소드를 구현한다.
3. 서블릿 매핑 작업
4. 웹 브라우저에서 서블릿 매핑 이름으로 요청


사용자 정의 서블릿 만들기
HttpServlet 클래스를 상속 받음
init( ),doGet( ),destor( ) 메소드를 오버라이딩해서 기능을 구현 (3개의 생명주기 메소드)


서블릿 wbe.xml에 설정해야 사용가능하나 복잡해진다.
그러므로 어노테이션을 사용한다 기호@사용==>소스 코드에 직접 기능을 설정
톰켓 7버전부터 추가된 기능
어노테이션이 적용되는 클래스는 반드시 HttpSevlet 클래스를 상속 받아야한다.
@WebServlet("/서블릿매핑이름");



서블릿 기본 기능
1.클라이언트로 부터 요청을 받는다
2.데이터베이스 연동과 같은 비지니스 로직을 처리한다.
3.처리된 결과를 클라이언트에 돌려준다.


요청이나 응답과 관련된 API는 javax.sevlet.http패키지에 있다.
요청과 관련된 API:javax.servlet.http.HttpServletRequest 클래스
응답과 관련된 API:javax.servlet.http.HttpServletResponse 클래스

▶HttpServletRequest의 여러가지 메소드

boolean authenticate(HttpServletResponse response)
현재 요청한 사용자가 ServletContext객체에 대한 인증을 위한 로그인 메커니즘을 사용한다.

String changeSessionId( )
현재 요청과 연관된 현재 세션의 id를 변경하여 새 세션 id를 반환한다.

String getContextPath( )
요청한 컨텍스트를 가리키는 URI를 반환한다.

Cookie[] getCookies( )
클라이언트가 현재의 요청과 함께 보낸 쿠키 객체들에 대한 배열을 반환한다.

String getHeader(String name)
특정 요청에 대한 헤더 정보를 문자열로 반환한다.

Enumeration<String> getHeaderNames( )
현재의 요청에 포함된 헤더의 name 속성을 enumeration으로 반환한다.

String getMethod( )
현재 요청이 GET, POST 또는 PUT 방식 중 어떤 HTTP 요청인지를 반환한다.

String getRequestURI( )
요청한 URL의 컨텍스트 이름과 파일 경로까지 반환한다.

String getServletPath( )
요청한 URL에서 서블릿이나 JSP 이름을 반환한다.

HttpSession getSession( )
현재의 요청과 연관된 세션을 반환한다. 만약 세션이 없으면 새로 만들어서 반환한다.



▶HttpServletResponse의 여러가지 메소드

void addCookie(Cookie cookie)
응답에 쿠키를 추가한다.

void addHeader(String name, String value)
name과 value를 헤더에 추가한다.

String encodeURL(String url)
클라이언트가 쿠키를 지원하지 않을 때 세션 id를 포함한 특정 URL을 인코딩한다.

Collection<String> getHeaderNames( )
현재 응답의 헤더에 포함된 name을 얻어온다.

void sendRedirect(String location)
클라이언트에게 리다이렉트(redirect) 응답을 보낸 후 특정 URL로 다시 요청하게 한다.

String getPathInfo( )
클라이언트가 요청 시 보낸 URL과 관련된 추가 경로 정보를 반환한다.


▶<form>태그를 이용한 서블릿에 요청하기
<form>태그 속성

name:<form>태그의 이름을 지정
        여러개의 form이 존재할 경우 구분하는 역할
        자바스크립트에서 <form>태그에 접근 할 때 자주사용

method:<form>태그 안에서 데이터를 전송 할 때 전송 방법을 지정
           GET 또는 POST로 지정한다. default GET방식

action:<form>태그에서 데이터를 전송할 서블릿이나 JSP를 지정한다.
         서블릿으로 전송할 때는 매핑 이름을 사용

encType:<form>태그에서 전송할 데이터의 endcoing 타입을 지정
           파일을 업로드할 multipart/form-data로 지정



▶서블릿에서 클라이언트의 요청을 얻는 방법
<form>태그로 전송된 데이터를 받아오는 메소드

String getParameter(String name)
name의 값을 알고 있을 때 그리고 name에 대한 전송된 값을 받아오는 데 사용한다.

String[] getParameterValues(String name)
같은 name에 대해 여러 개의 값을 얻을 때 사용한다.

Enumeration getParameterNames( )
name 값을 모를 때 사용한다.

▶서블릿 응답처리 방법
1.  doGet( )이나 doPost( ) 메서드 안에서 처리
2.  javax.servlet.http.HttpServletResponse 객체 이용
3.  setContentType( )을 이용해 클라이언트에게 전송할 데이터 종류(MIME-TYPE) 지정
4.  클라이언트(웹 브라우저)와 서블릿의 통신은 자바 I/O 스트림을 이용함

▶MIME-TYPE
서버(서블릿)에서 클라이언트(웹 브라우저)에게 데이터를 전송할 때는 어떤 종류의 데이터를 전송하는지 알려줘야한다.
이때 톰켓 컨테이너에서 미리 설정해 놓은 데이터 종류들을 MIME-TYPE(마임 타입)이라한다.

*HTML로 전송시 : text/html 
*일반 텍스트로 전송시 : text/plain
*XML 데이터로 전송시 : application/xml

웹 브라우저는 기본적으로 HTML만 인식하므로 서블릿에서 전송하는 대부분의 데이터는
MIME-TYPE을 text/html로 지정하면 된다.

만약 새로운 종류의 데이터를 지정하고싶으면 CATALINA_HOME\conf\web.xml 수정

▶서블릿이 클라이언트(웹 브라우저)에 응답하는 과정
1. setContType( )의 MIME-TYPE을 지정 (ex) response.setContentType("text/html;charset=UTF-8");
2. 데이터를 출력할 PrinterWriter 객체를 생성 (ex) PrintWriter out = response.getWriter();
3. 출력할 데이터를 HTML 형식으로 만든다.
4. PrinterWriter의 print( )나 println( )을 이용해 데이터를 출력 



▶GET/POST 방식
1. GET방식
서블릿에 데이터를 전송할 때는 데이터가 URL뒤에 name=value형태로 전송된다.
여러개의 데이터를 전송 할 때는 '&'로 구분해서 전송된다.
보안에 취약
전송 할 수 있는 데이터는 최대 255자이다.
기본 전송 방식
웹 브라우저에서 직접 입력해서 전송 가능 
서블릿에서는 doGet( )으로 전송된 데이터 처리

2.POST방식
서블릿에 데이터를 전송할 때는 TCP/IP 프로토콜 데이터의 HEAD영역에 숨겨진 채 전송된다.
보안에 유리
전송데이터 용량이 무제한이다.
처리 속도가 GET방식보다 느리다.
서블릿에서는 doPost( )를 이용해 데이터를 처리한다.


===================================================

JSP(Java Server Page)

<% %> : 스크립트릿(scriptlet)
html 코드 안에 자바 명령문을 입력
코딩 지역변수

<%= %>: 변수값이나 함수의 결과값을 출력
문자값,변수값,함수값 리턴

<%@ page %> : 지시자(directive)
페이지안에 사용되는 전반적인 환경을 결정해 주는 태그

<%! 선언부 %>
전역변수,함수

comment(주석)
html : <!-- 주석문 -->
jsp : <%-- 주석문 --%>


▶지시자(directive)
참고 : https://m.blog.naver.com/PostView.nhn?blogId=simjunbo&logNo=120212692689&proxyReferer=https:%2F%2Fwww.google.com%2F
<%@ 지시자 속성="값"...%>
page : jsp페이지 전반적으로 환경을 설정 할 때 사용
include : 현재 페이지내에서 다른 파일의 내용을 삽입할 때 사용
taglib : 태그 라이브러리에서 태그를 꺼내서 사용할 수 있는 기능

<%@ page import="java.utill.Scanner"%>
<%@ page errorPage="error.jsp"%>
	에러가 발생했을 때 보여줄 에러 페이지 설정
<%@ page isErrorPage="false"%> false:에러페이지 , true:에러페이지가 아님
	현재 페이지가 에러 페이지인지 아닌지 설정 t/f 



▶내장객체
프로그래머가 객체를 생성하는 과정없이 바로 사용할 수 있는 객체
내장 객체를 바로 사용할 수 있는 이유는 JSP가 실행될 때 객체를 자동으로
생성해 주기 때문이다.

out.print("hello JSP");

JSP에는 총 9개의 내장 객체가 제공된다.
입출력 관련 : request(클라이언트와 서버사이의 요청에 관련된 정보를 관리하는 객체
                 response
                 out
서블릿 관련 : page config
외부 환경 정보 제공 : session application pageContext
예외관련 : exception


▶JSP에서 다른 페이지로 이동하기 위한 방법

1.리다이렉트(redirect)방식
response객체의 sendRedirct()로 페이지를 이동하는 방법
브라우저의 URL을 변경하도록하여 페이지를 이동하는 방식으로 
request와 response객체가 유지되지 않는다.


2.포워드(forward)방식
서버 상에서 페이지가 이동되기 때문에 브라우저는 알아채지 못하고
URL도 변경되지 않는다. 또한 기존의 request와 response 객체는 유지
되어 이동된다.
포워드 방식으로 페이지를 이동하면 클라이언트 웹브라우저의 주소칸에
보이는 URL과 실제 웹브라우저 에서 로드하고 있는 문서가 서로 다르므로
사용자는 내부적으로 어떠한 일들이 일어나고 있는지 감지할 수가 없게 된다.

RequestDispatcher dispatcher=request.getRequestDispatcher("옮기고자하는파일명");  //객체화
dispatcher.forward(request,response);

forward( ) 메소드는 RequestDispatcher객체로 접근해야만 호출이 가능하다.
RequestDispatcher 객체는 request 객체의 getRequestDispatcher( ) 메소드를 호출하여 얻어낸다.
이렇게 얻어낸 RequestDispatcher객체로 forward( )메소드를 호출하면 
getRequestDispatcher( )메소드의 매개변수로 지정한 페이지로 이동된다.

forward( ) 메소드로 페이지를 이동하면서 데이터를 전송할 경우에는 기존의
request객체가 그대로 유지되기 때문에 setAttribute( ) 메소드로 request객체에
어트리뷰트 값으로 저장해서 보내준다.
	request.setAttribute("age",20);
이동한 페이지에서 어트리뷰트 값을 얻어온 후 사용하려면 getAttribute( ) 메소드의
매개변수로 어트리뷰트 이름을 지정해야 한다. getAttribute( )메소드는 리턴 타입이
Object형이므로 정수형(int)변수에 저장하려면 형변환 연산자를 사용해야 한다.
	int age=(Integer)request.getAttribute("age");


▶ get전송시의 인코딩
java.net.URLEncoder와 java.net.URLDecoder로 import 필요함
URLEncoder.encode() : 일반문자열을 웹에서 통용되는 형식으로 변환하는 역할
URLDecoder.decode() : 인코딩된 결과를 디코딩하는 역할



▶리다이렉트와 포워드 방식의 한글 전송
리다이렉트 방식 : sendRedirect( ) 메소드로 한글을 전송하려면
	         URLEncoder.encode( ) 메소드로 인코딩 과정을 거쳐야 한다.
             EX)     response.sendRedirect("main.jsp?name="+URLEncoder.encode("홍길동");

포워드 방식 : forward( )메소드는 한글 전송을 위해서 별다른 처리를 하지 않아도 된다.
         EX)    request.setAttribute("name","홍길동");
	   이렇게 넘겨진 String형 데이터를 이동한 페이지에서 얻어오려면 리턴 타입이 
	   Object형이므로 형변환 연산자를 이용해야한다.
                 String name = (String)request.getAttribute("name");


▶내장객체의 영역
내장 객체의 영역은 객체의 유효기간이라고도 불린다.
해당 객체가 얼마동안  살아있는가를 지정해 주는 것을 영역이라고 한다.

page 영역 : 하나의 JSP페이지를 처리할 때 사용되는 영역
request 영역 : 하나의 요청을 처리할 때 사용되는 영역
session 영역 : 하나의 브라우저와 관련된 영역
application 영역 : 하나의 웹 애플리케이션과 관련된 영역



▶
setAttribute(name,value) : 이름에(name)에 값(value)을 설정한다.
getAttribute(name) : 이름에 설정된 값을 가져온다.
getAttributeNames( ) : 현재 객체에 관련된 모든 속성의 이름을 가져온다.
removeAttribute(name) : 이름에 설정한 값을 삭제한다.

▶404,500 error페이지
   404,500 jsp파일을 따로만들고
WEB-INF 폴더안의 web.xml에서 이 코드를 추가해주면된다.
 
<error-page>
  	<error-code>404</error-code>
  	<location>/err/error_404.jsp</location>
  </error-page>
  
  <error-page>
  	<error-code>500</error-code>
  	<location>/err/error_500.jsp</location>
  </error-page>


▶예제
12_firstPage.jsp : pageContext,request,session,application 객체에 새로운 속성을 추가한 후
	        13_secondPage.jsp로 포워딩한다.
                      이 페이지에서 설정한 속성 값은 브라우저에 출력 할 수 없기 때문에 4개의 값을
                      콘솔창에 출력한다.
13_secondPage.jsp : 12_firstPage.jsp에서 설정한 속성 값을 브라우저에 출력한다.
                          페이지 속성을 제외한 3개 값이 출력된다.
14_thirdPage.jsp : 13_secondPage.jsp의 또다른 페이지를 출력하여 리다이렉트방식으로 요청되는 페이지로
                        firstPage.jsp에서 설정한 속성값을 브라우저에 출력한다.
                        페이지 속성과 요청 속성이 제외된 2개의 값이 출력된다.


▶액션태그(Action Tag)
JSP내에서 어떤 동작을 하도록 지시하는 태그,자바 코드를 좀더 간결화 하기 위한 목적
<jsp:forward> : 다른 사이트로 이동할 때 사용,페이지의 흐름을 제어
<jsp:include> : 정적 혹은 동적인 자원을 현재 페이지의 내용에 포함시킨다.
	       페이지를 모듈화 할 때 사용한다.
<jsp:useBean> : 빈(Bean)을 생성하고 사용하기 위한 환경을 정의한다.
<jsp:setProperty> : 액션은 빈에서 속성 값을 할당한다.
<jsp:getProperty> : 액션은 빈에서 속성 값을 얻어올 때 사용

액션 태그는 xml문법을 따른다. 시작 태그와 함께 종료 태그를 포함해야 한다.
액션태그에 속성값만 지정하고 내용이 없을 경우에는 XML 규칙에 의해 끝나는
태그를 따로 하지 않고 시작 태그의 마지막 부분을 "/>"로 마무리 한다.

<jsp:forward page="yellow.jsp">              //액션태그 포워드
      <jsp:param name="url" value="red.jsp"/>             //값을넘겨줄수도있다
      <jsp:param name="news" value="Hello,Action Tag!"/>
</jsp:forwoard>

<jsp:param> :   <jsp:forward>액션 태그로 이동하는 페이지에 정보를 추가하고
싶을 경우 사용하며 단독으로 사용하지 못하고 <jsp:include>나 <jsp:forward>
태그 내부에 기술하여 사용한다.

<jsp:include>액션 태그
웹 사이트의 페이지 상단에는 로고나 메인 메뉴 페이지 하단의 저작권 표시등은
모든 페이지에서 공통적으로 사용된다.
이런 공통된 내용까지 하나의 JSP페이지에 기술하는 것 보다 페이지 상단의 로고나
메인 메뉴는 header.jsp 페이지 하단의 저작권 표시 등은 footer.jsp에 나누어 두고
본문에 해당되는 내용을 기술하는 페이지에서 이들 header.jsp와 footer.jsp를
동적으로 포함하는 것이 좋다.
header.jsp와 footer.jsp를 포함 시킬때 <jsp:include>액션태그를 사용한다.




▶웹 페이지 연결 

☞<hidden>태그: HTML의 <hidden>태그

☞URL Rewriting : GET 방식으로 URL뒤에 정보를 붙여서 다른 페이지로 전송

☞쿠키 : 클라이언트 pc의 cookie 파일에 정보를 저장한 후 웹페이즈들이 공유
1)브라우저로 사이트에 접속
2)서버는 정보를 저장한 쿠키를 생성
3)생성된 쿠키를 브라우저로 전송
4)브라우저는 서버로부터 받은 쿠키 정보를 쿠키 파일에 저장
5)브라우저가 다시 접속해 브라우저에게 쿠키 전송을 요청하면
  브라우저는 쿠키 정보를 서버에게 넘긴다.
6)서버는 쿠키 정보를 이용해 작업


☞세션 : 서버 메모리에 정보를 저장한 후 웹 페이지들이 공유
세션(Session)
세션은 정보가 서버의 메모리에 저장
브라우저당 한개의 세션(세션id)가 생성
세션의 유효시간은 기본 30분
로그인 상태 유지 기능
클라이언트에서 요청이 서버로 최초로 오면 서버는 세션객체를 생성후
세션 id를 브라우저에 전송한다. 브라우저는 이 세션id를 브라우저가
사용하는 세션쿠키에 저장한다. 서버로부터 전송된 세션 id도 쿠키이고
쿠키이름은 jsessionId이다. 세션 id를 다시 서버로 전송하면 서버에서는 
전송된 세션id를 이용한다.

서블릿에서 세션을 이용하려면 HttpSession클래스 객체를 생성한다.
HttpSession객체는 HttpServletRequest의 getSession메소드를 이용한다.
getSession( ) : 기존의 세션객체가 존재하면 반환하고, 존재하지 않는다면 새로 생성
getSession(true) : 기존의 세션객체가 존재하면 반환하고, 존재하지 않는다면 새로 생성
getSession(false) : 기존의 세션객체가 존재하면 반환하고, 존재하지 않는다면 null반환

<HttpSession method>

Object getAttribute(String name) : 속성 이름이 name인 속성값을 Object타입으로 반환한다.
			     해당하는 속성 이름이 없을 경우 null값 반환

Enumeration getAttributeNames( ) : 세션 속성 이름등을 Enumeration객체 타입으로 반환

long getCreationTime( ) : 1970 1월1일0시0초를 기준으로 현재 세션이 생성된 시간까지 
		       경과한 시간을 계산하여 1/1000초 값으로 반환

String getId( ) : 세션에 할당된 고유 식별자를 String타입으로 반환

int getMaxInactiveInterval( ) : 현재 생성된 세션을 유지하기 위해 세션 유지 시간을 int 타입으로 반환

void invalidate( ) : 현재 생성된 세션을 소멸

boolean isNew( ) : 최초로 생성된 세션인지 기존에 생성되어 있었던 세션인지 판별

void removeAttribute(String name) : 세션 속성이름이 name인 속성을 제거

void setAtrribute(String name,Object value) : 세션 속성 이름이 name인 속성 값으로 value를 할당 

void setMaxIncativeInterval( ) : 세션을 유지하기 위한 세션 유지 시간을 초단위로 설정


▶세션과 쿠키의 차이 : https://hahahoho5915.tistory.com/32


▶서블릿 속성(attribute)
다음 세 가지 서블릿 클래스에 저장되는 객체 
ServletContext
HttpSession
HttpServletRequest

▶서블릿 스코프(scope)
서블릿에 바인딩된 속성에 대한 접근 범위
기능 : 
1)로그인 상태 유지 기능
2)장바구니 기능
3)MVC의 Model과 View의 데이터 전달기능

애플리케이션 스코프 :  ServletContext 속성은 애플리케이션 전체에 대해 접근 할수 있다.
세션 스코프 : HttpSession 속성은 브라우저에서만 접근 할 수 있다.
리퀘스트 스코프 : HttpServletRequest 속성은 요청/응답 사이클에서만 접근 할 수 있다.



▶URI패턴
실제 서블릿의 매핑 이름으로 서블릿 매핑 시 사용되는 가상의 이름이다.
클라이언트가 브라우저에서 요청 할 때 사용되며 반드시 /(슬래시)로 시작해야 한다.


▶Filter API
필터란? 브라우저에서 서블릿에 요청하거나 응답할 때 미리 요청이나 응답과 관련해
여러 가지 작업을 처리하는 기능

요청 필터
사용자 인증 및 권한 검사
요청시 요청 관련 로그 작업
인코딩 기능

응답 필터
응답 결과에 대한 암호화 작업
서비스 시간 측정

☞필터관련 API
java.server.Filter
javax.servlet.FilterChain
javax.servletFilterConfig

filter interface 에 선언된 메소드
destroy( )  
doFilter( ) : 요청/응답시 컨테이너에 의해 호출
init( ) 

Filter Config 메소드
getFilterName( ) : 필터 이름을 반환
getInitParameter(String name) : 매개변수 name에 대한 값을 반환
getServletContext( ) : 서블릿 컨텍스트 객체를 반환







▶Servlet Listener API

ServletContextAttributeListener : 
Context 객체에 속성 추가/제거/수정 이벤트 발생시 처리
attributeAdded( )
attributeRemove( )
attributeReplaced( )


HttpSessionListener : 
세션 객체의 생성/소멸 이벤트 발생 시 처리
sessionCreated( )
sessionDestory( )


ServletRequestListener :
클라이언트의 요청 이벤트 발생 시 처리
requestInitialized( )
requestDestroyed( )


ServletRequestAttributeListener :
요청 객체에 속성 추가/제거/수정 이벤트 발생 시 처리
attributedAdded( )
attributedRemoved( )
attributeReplaced( )


HttpSessionBindingListener : 
세션에 바인딩/언바인딩된 객체를 알려주는 이벤트 발생 시 처리
valueBound( )
valueUnbound( )


HttpSessionAttributeListener : 
세션 속성 추가/제거/수정 이벤트 발생 시 처리
attributedAdded( )
attributedRemove( )
attributeReplaced( )


ServletContextListener : 
컨텍스트 객체의 생성/소멸 이벤트 발생 시 처리
contextInitialized( )
contextDestoryed( )


HttpSessionActivationListener :
세션의 활성화/비활성화 이벤트 발생시 처리
sessionDidActivate( )
sessionWillPassivate( )



▶자바 빈(Java Bean)과 액션태그
==>자바 빈은 데이터를 저장 할 목적으로 사용한 클래스이다.
(ex)
package com.saeyan.javabeans;
public class MemberBean{
	private String name;   // (property)
	

	public String getName( ) {  //   (get+property이름) get메소드
		return name;
	}
	
	public String setName( ) {  //    (set+property이름) set메소드
		this.name=name;
	}

}

member.setName(request.getParameter("name"));      //member는객체
member.setId(request.getParameter("Id"));
member.setPwd(request.getParameter("password"));
member.setEmail(request.getParameter("email"));
member.setPhone(request.getParameter("phone"));

//위내용을 간단하게 사용하기위한 자바빈액션태그
자바빈 액션태그 
<jsp:setProperty property="*" name="member"/>        //member는객체



자바 빈 액션태그
<jsp:setProperty property = "*" name="member"/>

자바 빈 관련 액션태그
<jsp:userBean> : 자바 빈 객체를 생성한다.
<jsp:getProperty> : 자바 빈에서 정보를 가져온다.
<jsp:setProperty> : 자바 빈에 정보를 저장한다.


☞액션 태그를 사용하지 않고 객체를 생성하는 경우
<%@ page import ="com.saeyan.javabeans.MemberBean"%>
<%
	MemberBean member = new MemberBean( );  //객체생성
	member.setUserid( );
	member.getUserid( );
%>



☞import 사용 안할 경우
<%
	com.saeyan.javabeans.MemberBean member = new com.saeyan.javabeans.MemberBean( );
%>




☞액션 태그를 사용하여 객체를 생성하는 경우
<jsp:useBean class="com.saeyan.javabeans.MemberBean" id="member" scope="page"/>
class : 클래스 풀 네임(경로)
id : 객체 이름
scope : 범위(page, request, session, application)

<%
com.saeyan.javabeans.MemberBean member = new com.saeyan.javabeans.MemberBean( );
pageContext.setAttribute("member",member);
%>
위 액션 코드와 같은 코드



☞<jsp:userBean>의 scope속성
page : 자바 빈은 생성된 페이지 내에서만 접근되어 사용
         (해당 페이지에서만 자바 빈 객체를 사용할 수 있다)
request : 자바 빈이 생성된 요청을 수행 하는 페이지들에서 사용
            (요청 페이지까지 자바 빈 객체를 사용할 수 있다)
session :  자바 빈이 생성된 세션에서 요청을 처리하는 페이지들에서 사용
	(하나의 브라우저와 관련된 영역, 세션에 어트리뷰 값을 추가하여
               브라우저가 닫히기 전까지 자바 빈 객체를 사용할 수 있다)
application : 자바 빈이 생성된 응용 프로그램에 포함된 모든 페이지에서 사용
                 (톰캣 서버를 재시작하기 전까지 자바 빈 객체를 사용 할 수 있다)

범위를 생략할 경우 page가 기본 설정


☞<jsp:getProperty>액션 태그
자바 빈에서 정보를 얻어오는 액션 태그
<jsp:getProperty name="자바 빈 객체 이름" property="프로퍼티 이름"/>
자바 코드를 사용하여 회원의 이름 가져오기
<%=member.getName( ) %>
액션 태그를 사용하여 회원의 이름 가져오기
<<jsp:getProperty name="member" property="name"/>

get으로 시작하는 메소드인 getter는 액션 태그 중 <jsp:getProperty>를 사용한다
<jsp:getProperty> 액션태그는 private필드인 name 대신 getName( )을 호출하는
것이며 이를 위해서는 property에 메소드 이름에서 get 다음에 나오는 첫 글자를
소문자로 바꾸어서 property속성 값으로 적어 준다. 

name 속성에는 <jsp:useBean>태그에서 id와 반드시 일치해야 한다.

<jsp:useBean id="member" class="com.saeyan.javabeans.MemberBean"/>

<jsp:getProperty name="member" property="name"/>  //아래와 동일

<%=member.getName( ) %> //위와 동일


☞<jsp:setProperty>액션 태그도 값을 설정하는 것만 다르고 나머진 동일 
value로 값을 설정한다

프로젝트 생성시 jdbc연결
프로젝트 우클릭 -> Properties -> project Facets -> runtimes -> 톰캣체크