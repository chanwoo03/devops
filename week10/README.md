# 10주차 - Deployment와 Service

9주차에는 명령으로 배포했다. 이번에는 YAML 파일로 같은 상태를 적어 본다. `왜 굳이` 교안은 도커, 컴포즈, 쿠버네티스를 쓰는 이유를 생각하는 내용이고 추가 실행 코드는 없다.

## YAML 적용

저장소의 `week10/deployment.yaml`, `week10/service.yaml`이 이번 주 교안의 기본 예제다. 기존 `guestbook/k8s/deployment.yaml`은 11주차 설정까지 들어 있어서 지금은 이 파일을 쓴다. 9주차에서 `guestbook`을 이미 만들었다면 같은 이름의 Deployment에 적용된다.

```bash
cd ~/devops
minikube start --driver=docker
kubectl get nodes
kubectl config current-context
kubectl api-resources | grep -E '^deployments|^services'
cat week10/deployment.yaml
cat week10/service.yaml
kubectl apply -f week10/deployment.yaml --dry-run=server
kubectl apply -f week10/deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods --show-labels
kubectl get pods -l app=guestbook
kubectl get deploy,rs,pods
```

`dry-run`은 서버에서 검사만 하고 실제로 바꾸지 않는다. 9주차에 `kubectl create deployment`로 만들었다면 `last-applied-configuration` 경고가 한 번 나올 수 있다. 실제 `apply`에서 이 기록을 추가한다.

```bash
kubectl apply -f week10/service.yaml
kubectl get svc
kubectl describe svc guestbook
minikube service guestbook
```

마지막 명령은 터미널을 켜 둔 채 브라우저에서 확인한다. Service의 `port: 80`은 Service가 받는 포트, `targetPort: 5000`은 앱 포트다. 브라우저 확인 뒤 `Ctrl+C`.

`minikube service` 대신 확인할 때는 아래 명령을 쓴다. 이 방법은 Service를 통한 실제 분산 접속을 확인하는 방법과 다르다.

```bash
kubectl port-forward svc/guestbook 8080:80
```

## Pod 수 바꾸기와 자가 치유

```bash
kubectl scale deployment guestbook --replicas=4
kubectl get pods
kubectl get pods --show-labels
POD=$(kubectl get pods -l app=guestbook -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD"
kubectl get pods -w
```

`POD` 변수에는 현재 Pod 이름 하나가 들어간다. 4개로 다시 맞춰지면 `Ctrl+C`로 관찰을 끝낸다. 아래 명령은 Service 내부 주소로 요청을 보내는 교안 실습이다.

```bash
kubectl run lb-check --rm -i --restart=Never --image=busybox:1.37 -- sh -c 'for i in 1 2 3 4 5 6 7 8 9 10; do wget -q -T 3 -O- http://guestbook/healthz; echo; done'
kubectl scale deployment guestbook --replicas=2
kubectl get pods
```

명령으로 4개로 바꿔도 YAML에는 2개로 남는다. `kubectl apply -f week10/deployment.yaml`을 다시 실행하면 파일의 2개가 기준이 된다.

## 이미지 바꾸기와 롤백

교안의 v2를 내 컴퓨터에서 만든다. `templates/index.html`의 제목을 조금 바꾼 뒤 실행한다. 새 태그는 기존 이미지와 구분하기 위해 사용한다.

```bash
cd ~/devops/guestbook
nano templates/index.html
docker build -t guestbook:week10-v2 .
minikube image load guestbook:week10-v2
kubectl set image deployment/guestbook web=guestbook:week10-v2
kubectl rollout status deployment/guestbook
kubectl get pods -w
```

새 Pod가 `Running`이 되면 `Ctrl+C`. 이미지 게시까지 해보려면 같은 소스를 GHCR 태그로 빌드해서 push한 뒤 그 태그를 적용할 수 있다.

롤링 업데이트 중 Service 응답을 계속 확인하는 교안 실습이다. 이미지 변경 전에 다른 터미널에서 `kubectl run rollout-check`를 시작하고, 변경하는 동안 `kubectl logs -f rollout-check`로 본다. 로그 관찰은 `Ctrl+C`로 끝내고 `kubectl delete pod rollout-check`로 Pod도 지운다.

```bash
kubectl run rollout-check --restart=Never --image=busybox:1.37 -- sh -c 'while true; do date; wget -S -T 2 -O /dev/null http://guestbook/healthz; sleep 1; done'
kubectl logs -f rollout-check
kubectl delete pod rollout-check
```

```bash
docker build -t ghcr.io/chanwoo03/guestbook:week10-v2 .
docker push ghcr.io/chanwoo03/guestbook:week10-v2
kubectl set image deployment/guestbook web=ghcr.io/chanwoo03/guestbook:week10-v2
kubectl rollout status deployment/guestbook
```

배포 이력과 이전 버전으로 돌아가는 실습이다.

```bash
kubectl get rs
kubectl rollout history deployment/guestbook
kubectl rollout undo deployment/guestbook
kubectl rollout status deployment/guestbook
kubectl annotate deployment/guestbook kubernetes.io/change-cause="v1: 롤백 완료" --overwrite
kubectl rollout history deployment/guestbook
kubectl get rs
kubectl get pods
```

`rollout undo`는 클러스터의 배포를 되돌린다. Git 파일 자체는 바뀌지 않는다. 11주차는 `guestbook/k8s/`의 설정 파일을 사용한다.
