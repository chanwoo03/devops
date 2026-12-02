# 12주차 - GitHub Actions

## 공부한 내용

- CI는 코드를 합칠 때 자동으로 검사하고 테스트하는 과정.
- CD는 배포 가능한 상태를 유지하거나 실제 환경에 자동으로 배포하는 과정.
- 워크플로 파일 위치는 `.github/workflows/build.yml`.
- `on`은 실행 조건, `jobs`는 작업 묶음, `steps`는 작업 안의 단계.
- 린트는 코드를 실행하지 않고 오류를 찾음. 테스트는 실제 동작이 예상과 같은지 검사함.
- PR에서는 검사와 빌드를 하고, main 반영 후 조건을 만족하면 GHCR에 이미지도 올라감.

## 주요 명령어

앱 검사 명령어. `guestbook` 폴더 기준이며 필요한 패키지가 설치된 상태에서 사용.

```bash
ruff check . --select=E9,F
python -m unittest discover -s tests -v
```

Actions 실행 목록과 실패 로그.

```bash
gh run list --limit 5
gh run view --log-failed
gh pr checks --watch
```

## 정리

문법 오류나 변수 오타는 린트에서 잡을 수 있음.
`/healthz`가 200 대신 500을 반환하는 문제는 동작 테스트로 확인하는 부분.
명령의 종료 코드가 0이면 성공, 0이 아니면 실패로 처리됨.

CI에 빨간 표시가 뜨는 것과 머지가 차단되는 것은 다름. 브랜치 보호의 필수 검사 설정이 있어야 막힘.
`latest`는 계속 바뀔 수 있어서 커밋 해시 태그로 어떤 코드의 이미지인지 구분함.
이번 주차는 이미지 게시까지 자동화이고 쿠버네티스 배포는 아직 수동.
