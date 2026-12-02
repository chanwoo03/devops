# 11주차 - 쿠버네티스 설정과 상태 점검

## 공부한 내용

- ConfigMap은 제목, 색상 같은 일반 설정을 저장하는 것.
- Secret은 비밀번호 같은 값을 따로 관리하는 것. 이름이 Secret이어도 base64는 암호화가 아님.
- 환경 변수로 넣은 설정은 ConfigMap만 바꾼다고 바로 반영되지 않음. Pod가 새로 시작하면서 값을 읽음.
- 방명록 Pod들이 같은 Redis를 사용하면 서로 같은 글을 볼 수 있음.
- readiness는 요청을 받을 준비가 됐는지, liveness는 컨테이너를 다시 시작해야 하는지 검사함.
- requests는 배치할 때 고려하는 자원량, limits는 자원 사용 제한.

## 주요 명령어

설정 파일은 `guestbook/k8s/`에 있음.

```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/redis.yaml
kubectl apply -f k8s/deployment.yaml
kubectl get cm,secret

# 환경 변수에 새 설정 반영
kubectl rollout restart deployment/guestbook
kubectl rollout status deployment/guestbook
kubectl get pods
kubectl logs -l app=guestbook --tail=20
```

## 정리

readiness가 실패하면 `READY 0/1`이 되고 Service의 요청 대상에서 빠짐. 재시작하는 것은 아님.
liveness가 계속 실패하면 컨테이너가 재시작되면서 `RESTARTS`가 올라감.

오류 확인 순서는 `get pods` → `describe pod`의 Events → `logs`.
계속 재시작할 때는 `logs --previous`로 이전 로그를 볼 수 있음.
Secret도 디코딩하면 값이 보이기 때문에 실제 비밀번호가 들어 있는 파일은 Git에 올리면 안 됨.
