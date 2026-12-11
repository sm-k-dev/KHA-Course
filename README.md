# 🖥️ KH 정보교육원 국비 개발자 양성 과정 학습 저장소 (KHA-Course)

2026년 5월 26일부터 12월 5일까지, **KH정보교육원** 개발자 양성 과정(약 6개월, 일 8시간)을 수강하며 매일 배운 코드와 정리 노트를 그대로 쌓은 저장소입니다. 커밋 286개 · 파일 3,368개.

- **실습 코드:** Java 480개 · JSP 182개 · HTML 771개 · SQL 15개 (이클립스 Dynamic Web Project 형식)
- **정리 노트:** `note/`에 Markdown 99개 + HTML 70개, 그 밖에 실습 zip·PDF
- **DB:** MySQL 8 (강의 초반부터 끝까지 MySQL로 진행)

> 수업에서 받은 자료와 직접 작성한 실습을 가공 없이 남긴 **학습 기록**입니다. 코드보다 "무엇을 어떤 순서로 배웠는지"가 드러나도록 폴더를 강의 단원 기준으로 두었습니다.

---

## 교육 개요

| 항목 | 내용 |
|---|---|
| 기관 | [KH정보교육원](https://www.kh-academy.co.kr/) |
| 기간 | 2026. 05. 26 ~ 2026. 12. 05 (약 6개월, 일 8시간) |
| 목표 | Java 기반 웹 풀스택 개발 — 문법 → DB/SQL → 프론트엔드 → Servlet/JSP MVC → 프레임워크·CS 정리 |
| 저장소 | `main` 브랜치, 2026-05-26 첫 커밋 ~ 2026-12-04 마지막 커밋 |

**기술 스택**

| 구분 | 사용 |
|---|---|
| 언어 | Java, SQL, HTML5, CSS3, JavaScript |
| 웹 | Servlet/JSP, JSTL, JDBC, DBCP2 |
| DB | MySQL 8 |
| 라이브러리 | jQuery |
| 도구 | Eclipse, Apache Tomcat 9 / 10.1, Git / GitHub |
| 노트에서 다룬 범위 | Spring Core·Spring Boot·JPA·Thymeleaf, HTTP, CS, 보안·시큐어 코딩 |

> Spring / Spring Boot / JPA는 **소스 프로젝트가 아니라 `note/`의 정리 문서와 실습 zip**으로 남아 있습니다. 이 저장소의 실행 가능한 코드는 Servlet/JSP/JDBC 단계까지입니다.

---

## 저장소 구조

| 폴더 | 내용 | 파일 |
|---|---|--:|
| `java_lecture/` | Java 문법 단원별 실습 `01_JAVA` ~ `28_LambdaExpression`, 모듈 시스템 실습(`my_lib`, `my_module_a/b`, `my_application_1~3`) | 634 |
| `mysql/` | MySQL 실습 SQL `mysql1` ~ `mysql9` + `db_info.sql`, 조인·서브쿼리 예제 HTML | 13 |
| `html_lecture/` | HTML 기본 `02` ~ `05` (문서 구조, 텍스트·미디어, 폼) | 118 |
| `css_lecture/` | CSS `06` ~ `12` (선택자, 캐스케이딩, 색·폰트, 박스·레이아웃, 배경, 애니메이션·3D, Flex/Grid) | 264 |
| `js_lecture/` | JavaScript `01_variable` ~ `10_essentials` (DOM, 이벤트, 실습 예제) | 321 |
| `jQuery/` | `01_DO_Selector` ~ `05_jQuery_Plugin` + `project` | 407 |
| `jsp_lecture/` | Servlet/JSP 프로젝트 20여 개 — `pro05` ~ `pro15`, `pro16_Ajax`·`pro16_JSON`·`pro16_OpenApi_jQuery_Ajax`, `FunWeb` 계열, `CarProjectEdu`, `WebSocket` | 1,277 |
| `BoardApp/` | Servlet/JSP MVC 게시판 — Controller·Service·DAO·Dto + JSP, JDBC/DBCP2, MySQL | 32 |
| `note/` | 단원별 정리 노트(Markdown 99 · HTML 70)와 실습 zip·PDF·이미지 | 279 |
| `git_github_lecture/` | Git/GitHub 특강 PDF 5개 | 5 |
| `Servers/` | Eclipse에 등록한 Tomcat 9 / 10.1 서버 설정 | 15 |

### 진행 순서

```
java_lecture  →  mysql  →  html/css/js/jQuery  →  jsp_lecture + BoardApp  →  note(Spring·Boot·JPA·CS)
   Java 문법        SQL         프론트엔드              Servlet/JSP MVC            이론 정리
```

---

## 폴더별 내용

### `java_lecture/` — Java 문법
`01_JAVA`부터 `28_LambdaExpression`까지 단원 하나가 폴더 하나입니다. 변수·자료형·연산자·조건문·반복문에서 시작해 배열, 메서드, 클래스·객체, 생성자·오버로딩, 패키지, static, 상속·접근제어, 형변환, 추상 클래스·인터페이스, 중첩 클래스, 예외, 컬렉션·제네릭, IO, 스레드, 람다까지 이어집니다. 마지막에는 Java 모듈 시스템(`module-info`) 실습으로 `my_lib`, `my_module_a/b`, 그리고 이를 쓰는 `my_application_1~3`이 있습니다.

### `mysql/` — MySQL과 SQL
`mysql1.sql` ~ `mysql9.sql`이 단원 순서입니다.

| 파일 | 주제 |
|---|---|
| `mysql1.sql` | 주석과 SQL 기본 |
| `mysql2_object.sql` | 인덱스 등 데이터베이스 객체 |
| `mysql3_select.sql` | SELECT 기본 조회 |
| `mysql4_DML.sql` | INSERT / UPDATE / DELETE |
| `mysql5_dataType.sql` | MySQL 데이터 형식 |
| `mysql6_join.sql`, `mysql6_sqlProgramming.sql` | JOIN, SQL 프로그래밍 |
| `mysql7~9_database_and_table.sql` | 테이블 만들기, 데이터베이스 생성, 뷰 |

`db_info.sql`에 실습용 DB 정보가 있고, `mysql_join_master_class_final.html`·`subquery_practice_no_aggregate.html`은 조인·서브쿼리 연습 문제입니다.

### `html_lecture/`, `css_lecture/`, `js_lecture/` — 프론트엔드
- **HTML (`02`~`05`)**: 문서 구조, 텍스트·목록·표·이미지·오디오/비디오, 폼(input·select·fieldset·label)
- **CSS (`06`~`12`)**: 선택자와 캐스케이딩, 색·폰트·텍스트, 박스 모델·border, 2/3단 레이아웃, 배경·그라디언트, transform·transition·3D, Flex·Grid
- **JavaScript (`01`~`10`)**: 변수, 데이터 타입, 연산자, 제어문, 함수, 배열, 객체, DOM, 이벤트, 종합 실습(`10_essentials`)

여러 단원 폴더에 `*-result.html`처럼 결과 화면을 함께 두어 브라우저로 바로 열어 확인할 수 있습니다.

### `jQuery/` — 제이쿼리
`01_DO_Selector`(선택자), `02_Object_Handler_Method`(객체 조작), `03_Event`(이벤트), `04_Effect_Animation_Method`(효과·애니메이션), `05_jQuery_Plugin`(플러그인) 순서이고, `project`에 이를 모아 만든 예제가 있습니다.

### `jsp_lecture/` — Servlet / JSP
Eclipse Dynamic Web Project 여러 개가 단원별로 들어 있습니다.

- `pro05` ~ `pro15`: Servlet 기초, 요청 파라미터와 로그인 처리, Servlet + DAO/VO 회원 조회, 쿠키·세션, 서블릿 속성과 필터, JSP 기본·내장 객체·액션 태그, 파일 업로드/다운로드
- `pro16_Ajax`, `pro16_JSON`, `pro16_OpenApi_jQuery_Ajax`: Ajax·JSON·Open API 연동
- `FunWeb`, `FunWeb_include`, `FunWeb_join`, `FunWeb_join_result`, `FunWeb_study`, `FunWeb_study_el`: JSP 웹앱을 include·회원가입·EL 등으로 확장한 버전
- `CarProjectEdu`: Controller·Service·Dao·Vo로 나눈 MVC 구조와 `db/01_schema.sql`·`02_sample_data.sql`·`03_comment.sql`
- `WebSocket`: `ChatServer` 예제
- `Servers/`: 이 강의에서 쓴 Tomcat 설정

### `BoardApp/` — Servlet/JSP MVC 게시판
게시판 하나를 MVC로 끝까지 구현한 예제입니다.

```
src/main/java/com/board
├─ controller/BoardController.java
├─ service/BoardService.java
├─ dao/BoardDAO.java
└─ dto/BoardDto.java
src/main/webapp
├─ board/list.jsp · post.jsp · read.jsp · update.jsp · reply.jsp · delete.jsp
├─ schema.sql
└─ WEB-INF/lib/  commons-dbcp2, commons-pool2, commons-collections4, mysql-connector-java-8.0.25
```

`schema.sql`을 MySQL에서 먼저 실행한 뒤 Tomcat에 올리면 됩니다.

### `note/` — 정리 노트
단원별로 정리한 **Markdown 99개**와 **HTML 70개**, 그리고 실습 zip·PDF·이미지가 있습니다. 최상위 노트는 Java 기초·객체지향·컬렉션·람다/스트림, 메모리와 IO, 알고리즘, OS 메모리, RDBMS·키·정규화·트랜잭션·인덱스, SQL, CS 기본기, HTTP/HTML, JavaScript(비동기·이벤트 루프), jQuery, Servlet/JSP, MVC 계층, AJAX/REST, Spring Core와 동작 원리, CSS, 보안·시큐어 코딩 등으로 이어집니다.

하위 폴더:

| 폴더 | 내용 |
|---|---|
| `9_JSP_Board`, `9_Spring_boot_Basic`, `9_Spring_boot_JPA`, `9_SpringBoot_practice` | JSP 게시판, Spring Boot·JPA 강의 자료(PDF), 단계별 실습 zip |
| `springboot4☆` | Spring Boot 4 실습 정리(로그인·JWT·OAuth2·AWS 배포·GitHub Actions CI/CD 등) |
| `Additional_HandBook★`, `보충자료` | 단원별 보충 핸드북과 요약 자료 |
| `★0_Career_RoadMap` | 학습 로드맵과 목표 정리 |
| `AI_Code_Defect★` | AI 코드 결함 찾기 실습 |
| `FinalTeamProject☆`, `SemiTeamProject`, `Practice_project☆`, `PersonalProject☆` | 팀·개인 프로젝트 산출물과 회고 |

Markdown 노트는 GitHub에서 바로 읽히고, HTML 노트는 내려받아 브라우저로 열면 됩니다.

### `git_github_lecture/`, `Servers/`
- `git_github_lecture/`: Git 클라이언트 설치, 기본 명령, Eclipse 연동, 동작 원리 특강 PDF 5개
- `Servers/`: Eclipse에 등록해 쓰던 Tomcat 9.0 / 10.1 서버 설정

---

## 실행해 보려면

이 저장소는 강의 산출물이라 루트에 빌드 스크립트(`pom.xml`, `build.gradle`)가 없습니다. 각 실습은 Eclipse에서 `File → Import → Existing Projects into Workspace`로 폴더를 열고, `Servers/`의 Tomcat 9 또는 10.1을 연결해 실행합니다.

- **Java:** `java_lecture`의 각 단원은 일반 Java 프로젝트/소스입니다.
- **SQL:** MySQL 8에 접속해 `mysql/*.sql`, `BoardApp/src/main/webapp/schema.sql`, `jsp_lecture/CarProjectEdu/db/*.sql`을 순서대로 실행합니다.
- **웹 프로젝트:** `WEB-INF/lib`의 jar를 그대로 쓰므로 별도 의존성 설치가 필요 없습니다(JDBC는 DBCP2 + MySQL 커넥터).
- **HTML/CSS/JS/jQuery:** 해당 폴더의 `.html` 파일을 브라우저로 열면 됩니다.

---

## 학습 규칙

- **1일 1커밋** — 그날 배운 코드와 핵심 이론은 복습 후 커밋
- **의미 있는 커밋 메시지** — `[Java] 3일차: 컬렉션 프레임워크 실습`처럼 단원과 내용을 함께 기록
- **주석 남기기** — 다시 봤을 때 이해되도록 중요한 로직에 설명을 붙이기
