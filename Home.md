# SpringMVC Report

***
## 1. Controller
### 1.1 HomeController
<pre>1. HomeController는 처음 main view의 이름을 보내줍니다.
<br/>2. main view를 보내주기 전에 security 설정 파일에 root는<br/>
   접근 권한이 필요하도록 설정하였으므로 로그인 하지않았을 시 로그인 창을 띄어줍니다.
</pre> <br/>

### 1.2 LoginController
<pre>1. LoginController는 login 창의 이름을 보내줍니다.
<br/>2. 로그인 창을 보내기전에 @RequestParam을 이용해 로그인이<br/>
   실패하였거나 성공적으로 로그아웃 하였을 경우 메시지를 받아 model에<br/>
   메시지를 설정한 뒤 보내줍니다.
</pre> <br/>

### 1.3 SubjectController
<pre>1. SubjectController는 각 요청되는 서비스마다 필요한 작업을 해줍니다.
<br/>2. 원하는 값을 데이터베이스에 Service class를 이용해 데이터베이스에 저장하거나
<br/>3. Service class를 이용해 데이터베이스를 조회해 리턴되는 클래스를 전달합니다.
<br/>4. @RequestParam을 이용해 값을 전달받거나 검증 된 값을 Binding해서 출력하여 보여줍니다.
</pre> <br/>

***
## 2. Model
### 2.1 Subject
<pre>1. Lombok을 이용해 Getter와 Setter와 매개변수가 없는 생성자를 구현합니다.
<br/>2. 올바른 값이 저장되었는지 검증하기위해 각각의 변수에 유효성 검사를 합니다.
</pre> <br/>

***
## 3. View
### 3.1 enrolment.jsp
<pre>1. 새로운 과목을 수강 신청합니다.
<br/>2. subject를 생성하기 위해 Form 을 이용해 입력한 값을 createsubject로 전달합니다.
<br/>3. SubjectController에서 createsubject로 mapping 되어 필요한 작업을 합니다.
</pre><br/>

### 3.2 home.jsp
<pre>home.jsp는 요구되는 작업을 하이퍼링크로 걸어줍니다.</pre> <br/>

### 3.3 login.jsp
<pre>login.jsp는 Form을 이용해 사용자 아이디와 암호를 LoginController에
<br/>값을 보내 데이터베이스에서 값과 권한을 체크한 뒤 만약 로그인이 성공한다면
<br/>home을 띄어주고 실패한다면 실패 메시지를 login.jsp에 다시 띄어줍니다.</pre> <br/>

### 3.4 select_enrolment.jsp
<pre>2018년도 1학기 새로 신청한 과목을 보여줍니다.</pre> <br/>

### 3.5 subjects_by_semester.jsp
<pre>학년/학기별 이수 총 학점을 보여줍니다.</pre> <br/>

### 3.6 subjects_by_type.jsp
<pre>이수 구분별 학점내역을 보여줍니다.</pre> <br/>

### 3.7 subjects.jsp
<pre>선택한 학기와 년도의 들었던 과목들의 정보를 보여줍니다.</pre> <br/>

***
## 4. The other
### 4.1 DAO
#### 4.1.1 DAOsubjectDAO.java
<pre>Subject 데이터베이스에서 필요한 CURD 작업을 해줍니다.</pre>

#### 4.1.2 Bean Configure
<pre>1. 먼저 props에서 프로퍼티를 가져와서 jdbc 매핑합니다.
<br/>2. dbcp2를 사용하므로 패키지 이름을 주의하며 bean을 설정합니다.
<br/>3. component-scan을 이용해 자동으로 컴포넌트 annotaiton 해놓은 것을 빈으로 등록합니다.
</pre><br/>

### 4.2 Filter
#### 4.2.1 MyFilter
<pre>1. @WebFilter("/*")로 설정하여 모든 페이지를 filtering 합니다.
<br/>2. System.out.println(((HttpServletRequest)request).getRequestURI());
<br/>   를 이용해 requestURL만 출력합니다.
</pre>

#### 4.2.2 Bean Configure
<pre>home은 뭐다.</pre><br/>

### 4.3 Service
#### 4.3.1 DAOsubjectDAO.java
<pre>home은 뭐다.</pre>
#### 4.3.2 Bean Configure
<pre>home은 뭐다.</pre><br/>

### 4.4 Spring Security
#### 4.4.1 DAOsubjectDAO.java
<pre>home은 뭐다.</pre>
#### 4.4.2 Bean Configure
<pre>home은 뭐다.</pre><br/>