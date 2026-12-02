# 11주차 - 설정과 상태 점검

방명록 제목과 색상은 ConfigMap, Redis 비밀번호는 Secret으로 분리한다. 지금 저장소에 `configmap.yaml`, `redis.yaml`, `deployment.yaml`은 있다. 비밀번호 파일만 로컬에서 만든다.

## ConfigMap, Secret, Redis

```bash
cd ~/devops
cp guestbook/k8s/secret.yaml.example guestbook/k8s/secret.yaml
nano guestbook/k8s/secret.yaml
cat guestbook/k8s/configmap.yaml
cat guestbook/k8s/redis.yaml
cat guestbook/k8s/deployment.yaml
git check-ignore guestbook/k8s/secret.yaml
kubectl apply -f guestbook/k8s/configmap.yaml
kubectl apply -f guestbook/k8s/secret.yaml
kubectl get cm,secret
kubectl apply -f guestbook/k8s/redis.yaml
kubectl get pods,svc
kubectl apply -f guestbook/k8s/deployment.yaml
kubectl apply -f guestbook/k8s/service.yaml
kubectl rollout status deployment/guestbook
kubectl logs -l app=guestbook --tail=20
```

`secret.yaml`의 `CHANGE_ME`는 실습용 비밀번호로 바꾼다. Redis와 방명록이 같은 Secret을 읽는다. `git check-ignore`에 경로가 나오면 Git에서 제외된 상태다. 비밀번호는 README나 커밋에 적지 않는다.

```bash
kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
kubectl exec deployment/guestbook -- printenv APP_TITLE THEME_COLOR REDIS_HOST
```

첫 명령은 내 터미널에 비밀번호를 출력하므로 혼자 확인할 때만 실행한다. base64는 암호화가 아니다.

```bash
echo -n devops1234 | base64
echo ZGV2b3BzMTIzNA== | base64 -d; echo
echo devops1234 | base64
```

마지막 줄은 `echo`가 줄바꿈도 넣어서 인코딩 결과가 달라지는지 보는 실험이다.

## 설정을 바꿔 보기

```bash
kubectl edit configmap guestbook-config
kubectl rollout restart deployment/guestbook
kubectl rollout status deployment/guestbook
kubectl get pods
```

제목이나 색상을 바꾸고 Pod를 다시 띄워야 환경 변수에 새 값이 들어간다. 편집 실습 뒤에는 파일에 적힌 값으로 돌린다.

```bash
kubectl apply -f guestbook/k8s/configmap.yaml
kubectl rollout restart deployment/guestbook
kubectl rollout status deployment/guestbook
```

## /healthz, /readyz와 probe

`guestbook/k8s/deployment.yaml`에는 liveness `/healthz`와 readiness `/readyz`를 넣었다. liveness가 실패하면 컨테이너를 다시 시작하고, readiness가 실패하면 Service가 그 Pod로 요청을 보내지 않는다.

```bash
kubectl exec deploy/guestbook -- python -c "import urllib.request as u; print(u.urlopen('http://localhost:5000/healthz').read())"
kubectl exec deploy/guestbook -- python -c "import urllib.request as u; print(u.urlopen('http://localhost:5000/readyz').read())"
kubectl get pods
kubectl describe deployment guestbook
```

readiness 실패를 보려고 Redis를 잠시 0개로 만든다. 다른 터미널에서 `kubectl get pods -w`로 보면 `READY 0/1`이 보일 수 있다. 확인 뒤 바로 1개로 되돌린다.

```bash
kubectl scale deployment redis --replicas=0
kubectl get pods
kubectl get endpointslices -l kubernetes.io/service-name=guestbook -o yaml
kubectl run ready-check --rm -i --restart=Never --image=busybox:1.37 -- wget -T 3 -O- http://guestbook/
kubectl scale deployment redis --replicas=1
kubectl rollout status deployment/redis
kubectl get pods
```

`ready-check`의 접속 실패는 이 실험에서는 예상한 결과다.

이번에는 일부러 없는 probe 경로를 넣는다. `RESTARTS`가 올라가는 것을 본 뒤 원래 YAML로 돌린다.

```bash
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},"periodSeconds":5,"failureThreshold":2}}]}}}}'
kubectl get pods -w
```

재시작이 보이면 `Ctrl+C`로 관찰을 끝내고 다음을 실행한다.

```bash
POD=$(kubectl get pods -l app=guestbook -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod "$POD"
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/healthz","port":5000},"initialDelaySeconds":5,"periodSeconds":10,"failureThreshold":3}}]}}}}'
kubectl apply -f guestbook/k8s/deployment.yaml
kubectl rollout status deployment/guestbook
kubectl get pods
```

정상 경로로 다시 patch한 뒤 원본 YAML도 적용한다.

## 문제를 찾는 순서

```bash
kubectl get pods
POD=$(kubectl get pods -l app=guestbook -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod "$POD"
kubectl logs "$POD"
kubectl logs "$POD" --previous
kubectl get events --sort-by=.lastTimestamp
```

`get pods`에서 상태를 보고, `describe`의 Events에서 이유를 찾고, `logs`에서 앱 오류를 확인한다. `--previous`는 재시작한 컨테이너의 이전 로그를 볼 때 쓴다.

프로젝트에서는 방명록을 계속 사용한다. 도구를 쓴 이유와 직접 겪은 오류의 증상, 확인 명령, 원인, 해결 결과를 짧게 기록한다.
