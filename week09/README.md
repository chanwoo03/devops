# 9주차 - 쿠버네티스 첫 배포

Ubuntu에서 minikube를 사용했다. 아래 명령은 순서대로 하나씩 실행한다. `$`는 입력하지 않는다.

## 설치가 안 된 새 Ubuntu에서만

나는 이미 설치되어 있어서 다시 실행할 필요는 없다. 새 환경에서는 교안의 설치 명령을 쓴다.

```bash
K8SVER=$(curl -L -s https://dl.k8s.io/release/stable.txt)
curl -LO "https://dl.k8s.io/release/${K8SVER}/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64
kubectl version --client
minikube version
```

## 클러스터 확인

```bash
cd ~/devops
docker info --format '{{.ServerVersion}}'
kubectl version --client
minikube start --driver=docker
minikube status
kubectl config current-context
kubectl config get-contexts
kubectl get nodes
kubectl get nodes -o wide
kubectl cluster-info
kubectl get namespaces
kubectl get pods -n kube-system
kubectl get pods -A
```

`minikube Ready`가 나와야 다음으로 간다. 내 클러스터 이름은 `minikube`였다. 교안의 `kind-devops`는 kind를 쓸 때의 이름이라 여기서는 바꾸지 않는다.

## Pod 하나 실행

```bash
kubectl get pods
kubectl run mynginx --image=nginx
kubectl get pods -w
```

`Running`과 `READY 1/1`을 확인한 뒤 `Ctrl+C`로 관찰을 끝낸다.

```bash
kubectl describe pod mynginx
kubectl logs mynginx
kubectl exec -it mynginx -- sh
```

컨테이너 안에서는 `exit`으로 나온다. `describe`의 Events를 보면 이미지 받기, 컨테이너 생성, 시작 순서를 볼 수 있다.

```bash
kubectl port-forward pod/mynginx 8080:80
```

이 터미널을 켜 둔 채 `http://localhost:8080`을 연다. 내 경우 8080을 Docker의 `guestbook-nginx-1`이 쓰고 있었다. 충돌하면 아래처럼 확인하고 그 컨테이너를 멈춘다.

```bash
sudo ss -ltnp '( sport = :8080 )'
docker ps --format 'table {{.Names}}\t{{.Ports}}'
docker stop guestbook-nginx-1
kubectl port-forward pod/mynginx 8080:80
```

포트 연결은 `Ctrl+C`로 끝낸다. Docker nginx가 다시 필요하면 `docker start guestbook-nginx-1`을 쓴다.

## Pod와 Deployment 차이

먼저 단독 Pod를 지워서 다시 생기지 않는지 확인한다.

```bash
kubectl delete pod mynginx
kubectl get pods
```

이번에는 같은 이미지로 Deployment를 만든다. Pod 이름은 실행할 때마다 달라지므로 `get pods` 결과에서 복사한다.

```bash
kubectl create deployment mynginx --image=nginx --replicas=3
kubectl get deployments
kubectl get replicasets
kubectl get pods
kubectl get deploy,rs,pods
POD=$(kubectl get pods -l app=mynginx -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD"
kubectl get pods -w
```

`POD` 변수에는 현재 Deployment의 Pod 이름 하나를 넣었다. 새 Pod가 생겨 다시 3개가 되면 `Ctrl+C`를 누른다.

```bash
kubectl scale deployment mynginx --replicas=5
kubectl get pods
kubectl scale deployment mynginx --replicas=2
kubectl get pods
kubectl delete deployment mynginx
```

단독 Pod는 지우면 끝이었다. Deployment는 지정한 Pod 수를 유지했다.

## 내 방명록 이미지 실행

이 저장소의 이미지 태그를 사용한다. 이미 `guestbook` Deployment가 있다면 `create`는 건너뛰고 `kubectl get deployment guestbook`으로 확인한다.

```bash
kubectl create deployment guestbook --image=ghcr.io/chanwoo03/guestbook:c9db83d
kubectl get pods -w
kubectl get deployments
kubectl logs -l app=guestbook
kubectl port-forward deployment/guestbook 8080:5000
```

Pod가 `Running`이 되면 관찰 명령을 `Ctrl+C`로 끝낸다. 마지막 명령은 다른 터미널에서 실행하고 `http://localhost:8080`을 연다. 이 연결은 확인용이며 터미널을 끄면 끝난다.

이미지 다운로드가 안 될 때만 아래 방법을 시도한다.

```bash
docker pull ghcr.io/chanwoo03/guestbook:c9db83d
minikube image load ghcr.io/chanwoo03/guestbook:c9db83d
kubectl delete pod -l app=guestbook
kubectl get pods -w
```

다음 주에 같은 Deployment를 쓸 거라 지금은 지우지 않는다. 클러스터를 끄려면 `minikube stop`, 다시 켜려면 `minikube start --driver=docker`이다.

## 내가 막힌 부분

- `ContainerCreating`은 이미지 다운로드 중이었다. `kubectl describe pod mynginx`에서 `Pulled`, `Created`, `Started`를 확인했다.
- `kind-devops` context는 없었다. 지금 쓰는 것은 `minikube`이다.
- 8080은 Docker nginx가 쓰고 있었다. `docker ps`에서 어느 컨테이너인지 확인했다.

명령형은 `kubectl run`처럼 지금 만들라고 지시한다. 선언형은 YAML에 원하는 상태를 적고 `kubectl apply -f`로 반영한다. Deployment가 Pod 수를 계속 맞춰 주는 것도 확인한다.

Docker에서 `docker inspect web`의 `web`은 컨테이너 이름이다. `kubectl describe pod mynginx`의 `mynginx`는 Pod 이름이다. `docker exec -it web sh`의 `sh`는 컨테이너 안에서 실행할 셸이다.
