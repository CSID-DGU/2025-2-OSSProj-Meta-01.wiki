# Git Commit Message Convention
`Udacity Style`
```
type: Subject

Body (optional)

Footer (optional)
```

## Title
- 커밋 메시지의 Title은 `docs: README.md 수정`처럼 작성
- `docs`는 type, `Update README.md`는 Subject

### Type
Type의 종류
* feat: 새로운 기능 추가
* fix: 버그 수정
* docs: 문서 수정
* style: 코드 포맷 변경, 세미콜론 누락, 코드 변경 없음
* refactor: 프로덕션 코드 리팩터링
* test: 테스트 추가, 테스트 코드 리팩터링, 프로덕션 코드 변경 없음
* chore: 빌드 테스크 업데이트, 패키지 매니저 환경설정, 프로덕션 코드 변경 없음

### Subject
* 길이는 50자 이하로 작성한다.
* 명령형으로 작성한다. (ex. README.md 수정)
* 끝에는 마침표를 붙이지 않는다.

## Body (optional)
커밋 메시지는 대부분 Title만 읽어도 내용을 파악할 수 있어야 한다.
따라서, Body는 선택사항으로 커밋 메시지에 부가적인 설명이 필요할 때 작성한다.
* 길이는 72자 이하로 작성한다.
* Title과 Body 사이에는 한 줄의 공백을 추가한다.
* 커밋 메시지의 What과 Why에 대해 작성한다. How는 고려하지 않는다.

## Footer (Optional)
해결한 이슈 커밋의 ID, 해결하기 위해 참고한 커밋의 ID 등을 작성한다.

## 전체 예시
```
feat: Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequenses of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```