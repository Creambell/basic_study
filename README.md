# Basic Study

Java·Spring 학습 내용을 공유하는 게시판 프로젝트입니다. 회원 가입·로그인, 주제별 게시판 CRUD, 검색·페이지 이동, 댓글, 이미지 게시판, 관리자 기능이 있습니다.

이 문서는 `main` 브랜치의 코드를 따라 읽는 학습 안내입니다. 파일 링크를 누르면 해당 구현을 볼 수 있습니다.

## 1. 사용 기술과 역할

| 기술 | 담당하는 일 |
| --- | --- |
| Java 17 / Spring Boot 3.3.2 | 서버 실행, 요청 처리, 객체 관리 |
| Spring MVC | URL과 Controller 메서드 연결, HTML 화면 반환 |
| Thymeleaf / HTML / CSS | 서버 데이터를 화면에 표시하고 폼 구성 |
| JavaScript / jQuery | 클릭 처리, 화면 조작 |
| jQuery AJAX | 댓글 조회·등록·수정·삭제, 아이디 중복 확인 등 비동기 요청 |
| MyBatis | Java Mapper 메서드와 XML SQL 연결 |
| Oracle / JDBC | 데이터 저장·조회 |
| BCrypt | 회원 비밀번호 해시 처리 |
| Gradle Wrapper | 의존성 설치, 빌드, 실행 |

## 2. 내부 폴더 구조

핵심 파일을 중심으로 간추린 구조입니다.

```text
basic_study/
├─ build.gradle                         의존성, Java 버전, 테스트 설정
├─ gradlew / gradlew.bat                 Gradle 실행 도구
├─ gradle/wrapper/                       Gradle 버전 설정
└─ src/main/
   ├─ java/com/kh/spring/
   │  ├─ Application.java               서버 시작점
   │  ├─ HomeController.java            home.do 처리
   │  ├─ board/
   │  │  ├─ controller/BoardController.java
   │  │  └─ model/
   │  │     ├─ service/BoardService.java
   │  │     ├─ service/BoardServiceImpl.java
   │  │     ├─ dao/BoardMapper.java
   │  │     ├─ vo/                       Board, Reply, PageInfo, Image
   │  │     └─ exception/                게시판 예외
   │  ├─ member/                        회원 Controller와 model
   │  ├─ admin/                         관리자 Controller와 model
   │  └─ common/
   │     ├─ Pagination.java             페이지 정보 계산
   │     ├─ config/                     화면 경로, 정적 파일, 인터셉터 설정
   │     └─ interceptor/                로그인·관리자 확인
   └─ resources/
      ├─ application.properties         DB, MyBatis, 업로드 설정
      ├─ mappers/
      │  ├─ board-mapper.xml            일반 게시판 SQL
      │  ├─ member-mapper.xml           회원 SQL
      │  └─ admin-mapper.xml            관리자·이미지 관련 SQL
      ├─ static/                        정적 리소스
      └─ templates/
         ├─ index.html
         ├─ error/                      오류 화면
         └─ views/
            ├─ home.html
            ├─ common/                  공통 헤더·푸터
            ├─ board/                   목록·작성·상세·수정 화면
            ├─ member/                  로그인·가입·내 정보 화면
            └─ admin/                   관리자 화면
```

| 계층 | 여기서 작성하는 내용 | 실제 파일 |
| --- | --- | --- |
| Controller | 요청 값 받기, 세션 확인, Service 호출, 화면·응답 선택 | [BoardController.java](src/main/java/com/kh/spring/board/controller/BoardController.java) |
| Service 인터페이스 | 게시판에서 제공할 메서드 선언 | [BoardService.java](src/main/java/com/kh/spring/board/model/service/BoardService.java) |
| Service 구현체 | 처리 로직, Mapper 호출, 페이지 조회 범위 계산 | [BoardServiceImpl.java](src/main/java/com/kh/spring/board/model/service/BoardServiceImpl.java) |
| Mapper 인터페이스 | DB 작업을 Java 메서드로 선언 | [BoardMapper.java](src/main/java/com/kh/spring/board/model/dao/BoardMapper.java) |
| Mapper XML | SELECT·INSERT·UPDATE SQL 작성 | [board-mapper.xml](src/main/resources/mappers/board-mapper.xml) |
| VO | 계층 사이에 전달할 데이터 필드 | [Board.java](src/main/java/com/kh/spring/board/model/vo/Board.java) |
| View | 입력 폼, 데이터 표시, 버튼·AJAX 처리 | [board 화면 폴더](src/main/resources/templates/views/board) |

## 3. 로컬에서 실행하기

### 준비할 것

- JDK 17과 Git
- Oracle DB와 프로젝트용 계정
- 테이블·시퀀스·초기 데이터가 들어 있는 실습 DB

이 프로젝트는 MyBatis SQL로 기존 테이블에 접근합니다. 서버 실행만으로 테이블이 생성되지는 않습니다. 확인한 SQL에는 `"USER"`, `BOARD`, `REPLY`, `IMAGE` 테이블과 `USER_SEQ`, `BOARD_SEQ`, `REPLY_SEQ` 시퀀스가 사용됩니다. 특히 `insert ... values(...)` 형태가 있어 원래 실습 스키마의 컬럼 순서와 기본값도 맞아야 합니다. 기존 DB 생성 스크립트나 덤프를 준비한 뒤 진행하세요.

### 내려받고 DB 설정하기

```powershell
git clone https://github.com/Creambell/basic_study.git
cd basic_study
java -version
```

[application.properties](src/main/resources/application.properties)의 `spring.datasource.*`를 로컬 Oracle 접속 정보에 맞춥니다. 또는 PowerShell 환경 변수로 실행할 때만 덮어쓸 수 있습니다.

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:oracle:thin:@localhost:1521:orcl"
$env:SPRING_DATASOURCE_USERNAME = "YOUR_DB_USER"
$env:SPRING_DATASOURCE_PASSWORD = "YOUR_DB_PASSWORD"
.\gradlew.bat bootRun
```

위 URL은 SID가 `orcl`인 예시입니다. 서비스 이름을 쓰는 환경에서는 `jdbc:oracle:thin:@//localhost:1521/서비스이름`처럼 실제 설정에 맞춥니다. 첫 Gradle 실행에는 의존성을 내려받을 인터넷 연결이 필요합니다.

서버가 시작되면 브라우저에서 [홈 화면](http://localhost:8080/home.do)을 엽니다. 종료는 실행 터미널에서 `Ctrl+C`를 누릅니다.

macOS / Linux에서는 `./gradlew bootRun`을 사용합니다. IDE에서는 Gradle 프로젝트로 가져오고 JDK를 17로 지정한 뒤 [Application.java](src/main/java/com/kh/spring/Application.java)의 `main()`을 실행해도 됩니다.

### 이미지 경로와 테스트

현재 업로드 설정과 일부 Java 코드에 `C:/uploadFiles` 경로가 들어 있습니다. 이미지 기능을 사용할 때는 폴더 쓰기 권한을 확인하세요. 다른 OS나 경로로 옮길 때는 `application.properties`, `WebMvcConfig`, 업로드·삭제 메서드의 경로를 함께 확인해야 합니다.

```powershell
.\gradlew.bat test
.\gradlew.bat build
```

테스트가 DB에 접근하면 Oracle 준비도 필요합니다. 이 README 작성 과정에서는 실제 Oracle을 연결해 전체 서버를 실행하지 않았습니다.

## 4. 요청이 어떻게 이동하는가

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant C as BoardController
    participant S as BoardServiceImpl
    participant M as BoardMapper / XML
    participant D as Oracle
    B->>C: GET /UserBoard.bo?page=1
    C->>S: getListCount(100), selectBoardList(pi, 100)
    S->>M: 같은 목적의 Mapper 메서드 호출
    M->>D: SQL 실행
    D-->>M: 조회 결과
    M-->>S: Board 목록
    S-->>C: Board 목록
    C-->>B: Model을 Thymeleaf에 전달해 HTML 응답
```

1. 브라우저가 URL을 요청하면 Spring MVC가 `@GetMapping` 또는 `@PostMapping`이 붙은 메서드를 찾습니다.
2. Controller가 Service를 호출합니다. `@Autowired BoardService bService`에는 Spring이 `@Service`가 붙은 `BoardServiceImpl`을 연결합니다.
3. Service가 `BoardMapper`를 호출합니다. Mapper 구현 객체는 MyBatis가 만들어 줍니다.
4. XML의 `namespace`가 Mapper의 전체 클래스 이름과 연결되고, SQL의 `id`가 Mapper 메서드 이름과 연결됩니다.
5. 결과는 호출한 순서의 반대로 돌아옵니다. Controller가 `Model`에 데이터를 넣고 화면 이름을 반환하면 Thymeleaf가 HTML을 만듭니다.

Service로 이동하는 것은 서버 안에서 Java 메서드를 호출하는 과정입니다. `redirect:`를 반환하면 브라우저가 새 URL을 요청합니다.

### 이름이 연결되는 지점

```java
// BoardServiceImpl.java
public int insertBoard(Board b) {
    return bMapper.insertBoard(b);
}
```

```java
// BoardMapper.java
int insertBoard(Board b);
```

```xml
<!-- board-mapper.xml -->
<mapper namespace="com.kh.spring.board.model.dao.BoardMapper">
    <insert id="insertBoard">
        insert into board
        values(BOARD_SEQ.nextval, #{cateNo}, #{boardWriterNo}, #{boardWriterName},
               #{boardTitle}, #{boardContent}, 0, #{boardStatus},
               SYSDATE, SYSDATE)
    </insert>
</mapper>
```

`#{boardTitle}`은 전달한 `Board` 객체의 `boardTitle` 값을 SQL 매개변수로 바인딩합니다. 조회할 때는 `resultType="Board"`와 VO 별칭 설정을 사용합니다. `map-underscore-to-camel-case=true` 설정은 `BOARD_NO` 같은 컬럼을 `boardNo` 필드에 연결합니다.

## 5. 게시글 하나로 CRUD 따라가기

기본 방문자 게시판의 카테고리 번호는 `100`입니다.

| 단계 | 브라우저 요청 | Controller 메서드 | Service → Mapper → XML | 화면 |
| --- | --- | --- | --- | --- |
| 목록 R | GET `UserBoard.bo?page=1` | `UserBoard()` | `getListCount`, `selectBoardList` | `UserBoard.html` |
| 작성 폼 | GET `writeBoard.bo?cateNo=100` | `writeAdmin()` | 화면에 카테고리 전달 | `writeBoard.html` |
| 등록 C | POST `insertBoard.bo` | `insertBoard()` | `insertBoard` | 성공 후 카테고리 목록으로 이동 |
| 상세 R | GET `selectBoard.bo?bId=글번호&page=1&cateNo=100` | `selectBoard()` | `selectBoard`, 조건에 따라 `updateBoardCount` | `BoardDetail.html` |
| 수정 폼 | GET `editBoard.bo?bId=글번호&page=1&cateNo=100` | `editBoard()` | `selectBoard` | `UserBoardEdit.html` |
| 수정 U | POST `updateBoard.bo` | `updateBoard()` | `updateBoard` | 목록 이동 의도, 아래 주의점 참고 |
| 삭제 D | POST `deleteBoard.bo` | `deleteBoard()` | `deleteBoard` | 카테고리 목록으로 이동 |

### C — 글 등록

[writeBoard.html](src/main/resources/templates/views/board/writeBoard.html)의 폼은 `insertBoard.bo`에 POST를 보냅니다.

```html
<input name="boardTitle">
<textarea name="boardContent"></textarea>
<input type="hidden" name="cateNo">
```

폼의 `name`이 `Board` 필드 이름과 같아 `@ModelAttribute Board b`에 묶입니다. Controller는 세션의 `loginUser`에서 작성자 번호·이름을 가져오고, 상태를 `Y`로 설정한 뒤 `bService.insertBoard(b)`를 호출합니다.

Service → Mapper → XML의 INSERT를 거쳐 Oracle에 저장됩니다. 반환되는 `int`는 변경된 행 수입니다. 성공하면 `getBoardRedirect(100)`이 `redirect:UserBoard.bo`를 반환하고, 브라우저가 목록을 다시 요청합니다.

### R — 목록과 상세

목록은 전체 개수를 먼저 세고 `Pagination.getPageInfo()`로 페이지 정보를 만듭니다. Service는 `(현재 페이지 - 1) × 페이지당 글 수`로 offset을 구해 MyBatis `RowBounds`에 전달합니다.

Controller의 `model.addAttribute("board", list)`가 목록 데이터를 화면에 전달합니다. `return "UserBoard"`는 화면 이름입니다. [TemplatResolverConfig.java](src/main/java/com/kh/spring/common/config/TemplatResolverConfig.java)가 `templates/views/board/UserBoard.html` 등을 찾아 렌더링합니다.

상세 화면은 목록과 같은 `board` 키에 글 한 개를 담습니다. `BoardDetail.html`의 `th:text="${board.boardTitle}"`이 제목을 출력합니다. `selectBoard(bId, cateNo, currentUserNo)` 구현에서는 작성자가 아닌 사람이 조회하면 조회수 증가를 시도합니다.

### U — 글 수정

[UserBoardEdit.html](src/main/resources/templates/views/board/UserBoardEdit.html)은 기존 글을 보여주고 `boardNo`, `page`, `cateNo`를 hidden input으로 전송합니다. 사용자가 바꾼 `boardTitle`, `boardContent`도 함께 `updateBoard.bo`로 POST됩니다.

Controller → `BoardService.updateBoard()` → `BoardServiceImpl.updateBoard()` → `BoardMapper.updateBoard()` → XML UPDATE 순서로 실행됩니다. 어떤 글을 바꿀지는 `WHERE BOARD_NO = #{boardNo}`가 결정합니다.

### D — 글 삭제

[BoardDetail.html](src/main/resources/templates/views/board/BoardDetail.html)의 삭제 확인 버튼은 폼 action을 `deleteBoard.bo`로 설정해 전송합니다. 폼의 `bId`가 Controller의 `@RequestParam("bId")`로 들어갑니다.

XML은 `DELETE FROM` 대신 `UPDATE BOARD SET BOARD_STATUS = 'N'`을 실행합니다. 행은 남아 있고, 일반 목록·상세 조회의 `BOARD_STATUS = 'Y'` 조건에서 제외됩니다.

## 6. 댓글에서 AJAX와 jQuery가 하는 일

댓글 코드는 [BoardDetail.html](src/main/resources/templates/views/board/BoardDetail.html)의 스크립트에 있습니다.

| 코드 | 역할 |
| --- | --- |
| `$('#replySubmit').click(...)` | jQuery로 댓글 등록 클릭 처리 |
| `$('#replyContent').val()` | 입력한 댓글 읽기 |
| `$.ajax(...)` | 서버에 비동기 HTTP 요청 보내기 |
| `@ResponseBody` | Controller 결과를 응답 본문으로 보내기 |
| `loadComments(boardNo)` | 댓글 목록을 다시 받아 화면 갱신 |

```text
댓글 등록 버튼
→ $.ajax POST insertReply.bo (boardNo, replyContent)
→ Controller가 Reply 객체 생성 + 세션 작성자 설정
→ Service.insertReply → Mapper.insertReply → XML INSERT
→ "success" 응답
→ loadComments(boardNo)
→ GET getReplyList.bo
→ 댓글 목록 JSON 응답
→ jQuery가 표를 다시 그림
```

댓글 수정은 `updateReply.bo`, 삭제는 `deleteReply.bo`를 호출합니다. HTML 폼 제출은 새 페이지로 이동하고, 이 댓글 AJAX는 현재 페이지의 댓글 영역을 갱신합니다.

## 7. 새 게시판을 만들 때 작업하는 순서

이 프로젝트의 주제별 게시판은 `BOARD` 테이블을 공유하고 `CATE_NO`로 구분합니다. 기존 글 구조를 그대로 쓰는 새 카테고리를 추가한다면 다음 순서로 작업합니다.

1. **DB와 데이터 확인** — 사용할 카테고리 번호를 정하고, DB에 카테고리 제약이나 참조 테이블이 있으면 해당 데이터를 준비합니다.
2. **화면 작성** — `templates/views/board/`에 목록 HTML을 만들고 글쓰기 링크에 새 `cateNo`를 전달합니다. 폼의 `name`은 VO 필드와 맞춥니다.
3. **Controller 연결** — 목록 URL을 `@GetMapping`으로 추가하고 새 번호로 `getListCount`, `selectBoardList`를 호출합니다.
4. **이동 경로 연결** — `getBoardRedirect()`, `getBoardViewName()`, 공통 메뉴, 상세·수정 화면의 카테고리별 이동 코드를 확인해 새 게시판을 연결합니다.
5. **Service 확인** — 기존 카테고리 조회·CRUD 메서드를 재사용합니다. 새 처리 로직이 필요하면 `BoardService`에 선언하고 `BoardServiceImpl`에 구현합니다.
6. **Mapper와 SQL 확인** — 기존 SQL은 `cateNo`를 받습니다. 새 DB 작업이 필요하면 Mapper 메서드와 동일한 `id`로 XML SQL을 추가합니다.
7. **직접 흐름 확인** — 로그인 → 목록 → 등록 → 상세 → 수정 → 삭제 순으로 실행하고 검색·페이지 이동도 확인합니다.

새 필드를 추가한다면 DB 컬럼, `Board.java`, INSERT·SELECT·UPDATE SQL, 입력 폼, 출력 화면을 함께 맞춥니다.

## 8. 공부하면서 확인할 현재 코드의 주의점

이 문서가 기준으로 삼은 `main`에는 이전 보완 브랜치 `codex/fix-board-member-access`의 변경이 아직 반영되지 않았습니다.

- 수정 성공 분기에서 `"redirect:" + getBoardRedirect(cateNo)`를 반환합니다. helper 자체에 이미 `redirect:`가 있어 이동 문자열이 중복됩니다.
- `viewBoard.bo`는 Model에 `b`를 넣지만 상세 템플릿은 `board`를 참조합니다. 위 CRUD 학습은 `selectBoard.bo`를 기준으로 따라가세요.
- Spring Boot 게시판의 반환 이름은 `SpringBootBoard`, 실제 HTML 파일은 `SpringbootBoard.html`로 대소문자가 다릅니다.
- 글·댓글 수정과 삭제는 화면에서 버튼을 숨기는 것에 더해 서버와 SQL에서 작성자를 확인해야 합니다. 현재 `main`의 일반 수정·삭제 SQL에는 작성자 조건이 없습니다.
- 로그인 검사는 [WebMvcConfig.java](src/main/java/com/kh/spring/common/config/WebMvcConfig.java)의 인터셉터 경로 설정을 따릅니다. `.bo` 요청은 로그인 후 접근하도록 연결되어 있습니다.

## 9. 코드 읽는 추천 순서

[writeBoard.html](src/main/resources/templates/views/board/writeBoard.html)에서 폼 action과 name을 확인한 뒤, [BoardController.java](src/main/java/com/kh/spring/board/controller/BoardController.java)의 `insertBoard()`를 찾으세요. 이어서 [BoardService.java](src/main/java/com/kh/spring/board/model/service/BoardService.java) → [BoardServiceImpl.java](src/main/java/com/kh/spring/board/model/service/BoardServiceImpl.java) → [BoardMapper.java](src/main/java/com/kh/spring/board/model/dao/BoardMapper.java) → [board-mapper.xml](src/main/resources/mappers/board-mapper.xml)의 `insertBoard`를 따라가면 됩니다.

디버거 중단점을 Controller와 Service에 걸고 글을 한 번 등록해 보세요. `b.boardTitle`, 세션의 `loginUser`, Mapper 반환값을 차례로 확인하면 입력한 값이 DB까지 전달되는 과정을 볼 수 있습니다.
