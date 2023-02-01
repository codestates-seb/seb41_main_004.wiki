<h1>Git Convention</h1>

<h2>1. Issue</h2>
<ul>
<li>이슈 생성시 적절한 라벨과 프로젝트를 지정 후 게시합니다.</li>
<li>template
<ul>
<li>
<p>title</p>
<pre><code class="language-markdown">[scope] title
※ scope: 해당 이슈와 관련된 도메인
※ title: 작업에 대한 요약
</code></pre>
<pre><code class="language-markdown">[auth/login] 로그인 기능 구현
</code></pre>
</li>
<li>
<p>body</p>

<pre><code class="language-markdown">
### 하고자 하는 작업이 무엇인가요?
로그인 관련한 사용자 인증 기능을 구현합니다.

### 해당 기능을 구현하기 위해 할 일이 무엇인가요?
- [ ] web security 설절
- [ ] 유저네임, 비밀번호 검증 기능 구현
- [ ] 검증의 성공/실패에 따른 로직 구현

### 예상 작업 시간
1d
</code></pre>

</li>
</ul>
</li>
</ul>
<h2>2. Branch 생성 규칙</h2>
<ul>
<li>기본 형식 : [type]/[scope]</li>
</ul>
<pre><code class="language-bash">git branch auth/login
# 또는
git switch -c auth/login
</code></pre>
<ul>
<li>기능 구현이 완료되면  Branch PR 합니다.</li>
<li>Pull Request 후 Merge된 브랜치는 삭제합니다.</li>
</ul>
<h2>3. Pull request</h2>
<ul>
<li>기본적으로 PR은 이슈를 기준으로 작성합니다.</li>
<li>Hotfix 등 급한 사항이 아니면 Issue 생성 후 PR을 권장합니다.</li>
<li>template
<ul>
<li>
<p>body</p>

<pre><code class="language-markdown">## 개요
로그인 과정을 백엔드 부분 구현하였습니다.

## 주요 작업사항
- web security 설절
- jwt 생성하는 tokenizer 클래스 구현
- UserDetailService 구현
- 사용자 정보가 입력됐을 때 credential 확인하는 과정 구현(Authentication)
- 생성된 jwt를 이용하여 로그인힌 사용지에게 요청이 들어왔을 때 필요한 jwt 유효성 검증 과정 구현

## 기능 외 변경사항(개발 범위 외 수정된 사항 등)
- UserDetailService 구현 과정에서 입력하는 회원(Member) 정보의 값이 달라졌습니다.

## 기타
- web security 설정에 따라 api별로 토큰 인증을 필요로 할 수 있습니다. 각 도메인 담당자 확인 필요.
- web security 설정에 따라 cors 이슈가 발생할 수 있습니다. 문제 생기면 이슈 제보 부탁드립니다.
- 현재 access token 만료시 refresh token르오 새로운 토큰 생성하는 로직은 없습니다. 27일 구현 예정.
</code></pre>

</li>
</ul>
</li>
</ul>
<h2>4. Commit</h2>
<ul>
<li>
<p>하나의 커밋은 되도록 티켓(Issue)의 작업으로 합니다.</p>
</li>
<li>
<p>templateese</p>
<ul>
<li>
<p>template</p>
<pre><code class="language-markdown">[#issue-no] tag: summary
※ tag: tag에 대한 설명은 하단 테이블을 참조하세요.
※ summary: 어떤 내용을 수정하는지 간략하지만 확실히 알 수 있도록 한글로 기입합니다.
※ issue-no: 해당 커밋과 관련된 이슈의 번호를 첨부합니다.
</code></pre>
<pre><code class="language-markdown">[#23] feat: 구글 OAuth2를 통한 비회원 회원가입 기능 구현
[#24] design: 질문게시판 게시글 제목 및 본문 간격 조정
</code></pre>
</li>
</ul>
</li>
<li>
<p>commit type</p>

| tag    | description                                              |
| ------ | -------------------------------------------------------- |
| feat   | 새로운 기능을 추가한 경우                                      |
| fix    | 버그를 고친 경우                                             |
| docs   | 문서 또는 주석 관련 (md 파일 등)                               |
| style  | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우                |
| refact | 프로덕션 코드 리팩터링                                         |
| test   | 테스트 추가, 테스트 리팩터링 (프로덕션 코드 변경 없음)                |
| chore  | 빌드 태스크 업데이트, 패키지 매니저 설정할 경우 (프로덕션 코드 변경 없음) |
| deploy | 통합 및 배포와 관련된 작업                                     |

</li>
</ul>
