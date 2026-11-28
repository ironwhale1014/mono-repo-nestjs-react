# Pull Request 규칙

PR은 변경 사항을 공유하고 검토한 뒤 대상 브랜치에 반영할 때 사용한다. 하나의 PR에는 하나의 목적과 관련된 변경을 담고, 제목에는 변경 대상과 결과를 간결하게 적는다. 커밋과 같은 유형을 사용할 수 있다.

```text
feat(nestjs): 사용자 로그인 API 추가
fix(react): 로그인 오류 메시지 수정
```

본문에는 변경 배경과 주요 내용, 검증 방법과 결과를 적는다. 관련 이슈가 있다면 번호를 연결한다. UI 변경에는 확인할 수 있는 스크린샷을 첨부하고, DB 스키마나 환경변수, 호환성, 배포 순서에 영향이 있다면 함께 설명한다.

```markdown
## 변경 내용
- 주요 변경 사항

## 검증
- 실행한 테스트와 결과
- 확인하지 못한 항목과 이유

## 관련 이슈
Closes #12
```

`Closes #12`는 PR이 저장소의 기본 브랜치에 병합될 때 연결된 이슈를 자동으로 닫는다. 이슈를 계속 열어둘 필요가 있다면 `#12`로만 참조한다. [GitHub 이슈 연결 문서](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

검토를 요청하기 전에 변경 내용과 검증 결과를 확인한다. 진행 중인 작업을 공유할 때는 Draft PR을 사용할 수 있다. 리뷰 의견을 반영하고, 설정된 CI와 브랜치 보호 조건을 확인한 뒤 병합한다. [GitHub PR 문서](https://docs.github.com/en/pull-requests/reference/pull-requests)
