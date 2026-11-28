# Todo List

할 일을 등록하고 마감일과 완료 상태를 관리하는 웹 게시판입니다. Spring MVC가 브라우저 요청을 처리하고, MyBatis를 통해 Oracle에 데이터를 읽고 쓰는 흐름을 실습했습니다.

| 구분 | 내용 |
| --- | --- |
| 교육기관 | 한국정보교육원 |
| 유형 | 개인 실습 |
| 기간 | 2024.04.01 ~ 2024.04.10 |
| 기술 | Java 11, Spring Framework, Spring MVC, MyBatis, Oracle, JSP, Bootstrap |
| 개발 환경 | Spring Tool Suite, Maven |

## 구현 내용

- 제목, 작성자, 마감일을 입력해 할 일을 등록하고 목록과 상세를 조회합니다.
- 등록한 할 일의 제목, 마감일, 완료 상태를 수정하거나 항목을 삭제합니다.
- Controller에서 요청을 처리하고 Service와 MyBatis Mapper를 거쳐 Oracle의 할 일 데이터를 관리합니다.

## 코드 살펴보기

- 목록·등록·조회·수정·삭제 요청 — [TodoController.java](src/main/java/com/keduit/controller/TodoController.java)
- Oracle 조회·변경 SQL과 화면 — [TodoMapper.xml](src/main/resources/com/keduit/mapper/TodoMapper.xml) · [Todo JSP](src/main/webapp/WEB-INF/views/todo)

로컬에서 실행하려면 Oracle에 `t_todo` 테이블과 `seq_todo` 시퀀스를 준비하고, Spring 데이터 소스의 연결 정보를 로컬 환경에 맞춥니다. Maven WAR를 Servlet 호환 서버에 배포한 뒤 컨텍스트 경로 아래의 `/todo/list`로 접속합니다.
