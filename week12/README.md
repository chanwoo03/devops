# 12주차 - GitHub Actions

`.github/workflows/build.yml`이 교안의 CI 코드다. PR에서는 린트, 테스트, 이미지 빌드를 확인하고, main에 반영되면 GHCR에 이미지를 올린다. `guestbook/tests/test_app.py`가 테스트 코드다.

## 먼저 내 컴퓨터에서 검사

```bash
cd ~/devops
git status --short
cat .github/workflows/build.yml
cat guestbook/tests/test_app.py
cd guestbook
docker run --rm -v "$PWD":/app -w /app -e PYTHONDONTWRITEBYTECODE=1 python:3.12-slim sh -c "pip install -q ruff -r requirements.txt && ruff check . --select=E9,F --no-cache && python -m unittest discover -s tests -v"
```

마지막 명령의 종료 코드가 0이면 검사가 통과한 것이다. 로컬에 Python 패키지가 이미 있으면 아래처럼 각각 실행해도 된다.

```bash
ruff check . --select=E9,F
python -m unittest discover -s tests -v
```

## PR에서 CI 확인

여기부터 Git 명령은 작업 트리가 깨끗할 때 진행한다. 현재 다른 파일을 수정 중이면 먼저 `git status`로 확인하고 그 작업을 끝낸 뒤 시작한다.

```bash
cd ~/devops
git switch main
git pull --ff-only
git switch -c study/week12-ci
nano guestbook/templates/index.html
git diff
git add guestbook/templates/index.html
git commit -m "week12: CI 동작 확인"
git push -u origin study/week12-ci
gh pr create --fill
gh pr checks --watch
```

PR에서 초록 표시가 나오면 검사에 통과한 것이다. 내용을 확인하고 병합하면 main에 대한 워크플로가 GHCR 이미지를 게시한다.

```bash
gh pr merge --squash --delete-branch
git switch main
git pull --ff-only
gh run list --limit 5
gh run watch
gh run view --log-failed
```

`gh run watch`는 실행 중일 때 쓴다. 수동 실행도 교안에 있다.

```bash
gh workflow run build.yml --ref main
gh run list --limit 5
```

이미지 태그는 커밋 해시로 확인한다. Actions가 이미지를 올린 뒤 수동 배포까지 해보려면 아래 명령을 쓴다.

```bash
IMAGE_TAG=$(git rev-parse --short=7 HEAD)
kubectl get deploy guestbook -o jsonpath='{.spec.template.spec.containers[*].name}'; echo
kubectl set image deployment/guestbook "web=ghcr.io/chanwoo03/guestbook:$IMAGE_TAG"
kubectl rollout status deployment/guestbook
```

`IMAGE_TAG`는 main의 현재 커밋 앞 7자리다. Actions에 같은 태그의 이미지가 올라간 것을 확인한 뒤 적용한다. 여기서는 쿠버네티스 배포가 아직 수동이다. 다음 주에 GitOps로 바꾼다.

## 일부러 실패시키는 실습

교안의 오류 실험이다. 이 실습은 별도 브랜치에서 한다. PR의 CI가 빨갛게 실패하는 것까지 본 뒤, 잘못 넣은 마지막 줄을 지우고 다시 push한다. main에는 깨진 코드를 넣지 않는다.

```bash
cd ~/devops
git switch main
git pull --ff-only
git switch -c study/week12-ci-error
echo 'def broken(:' >> guestbook/app.py
git add guestbook/app.py
git commit -m "week12: 문법 오류 실험"
git push -u origin study/week12-ci-error
gh pr create --fill
gh pr checks --watch
gh run view --log-failed
```

실패 로그에서 문법 오류 위치를 본다. 원래 코드로 고쳐서 다시 검사한다.

```bash
sed -i '$d' guestbook/app.py
python3 -m compileall guestbook/app.py
git add guestbook/app.py
git commit -m "week12: 문법 오류 수정"
git push
gh pr checks --watch
```

`sed -i '$d'`는 마지막 줄을 지운다. 마지막 줄이 정말 실험 때 추가한 줄인지 먼저 `tail -n 3 guestbook/app.py`로 확인한다. 테스트가 통과한 뒤 PR을 병합하거나, 실험용 PR을 닫고 브랜치를 지워도 된다.

## 이번 주 정리

린트는 문법과 이름 오타를 찾고, 테스트는 `/healthz` 같은 동작을 확인한다. `git push`만으로 이미지가 만들어지는 게 아니라, push를 계기로 Actions가 워크플로를 실행한다.
