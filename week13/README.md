# 13주차 - GitOps와 모니터링

12주차까지는 새 이미지를 만든 뒤 `kubectl set image`로 배포했다. 이번에는 Git의 YAML을 바꾸면 Argo CD가 클러스터에 반영하는 흐름을 확인한다.

## Argo CD 설치와 접속

11주차에서 만든 `guestbook/k8s/secret.yaml`은 Git에 올리지 않는 로컬 파일이다. 먼저 그것과 minikube 상태를 확인한다.

```bash
cd ~/devops
minikube start --driver=docker
kubectl get nodes
test -f guestbook/k8s/secret.yaml && echo 'secret 파일 있음'
kubectl apply -f guestbook/k8s/configmap.yaml
kubectl apply -f guestbook/k8s/secret.yaml
kubectl apply -f guestbook/k8s/redis.yaml
kubectl apply -f guestbook/k8s/deployment.yaml
kubectl apply -f guestbook/k8s/service.yaml
kubectl get pods,svc
```

Argo CD는 별도 네임스페이스에 설치한다. 이미 `argocd`가 있으면 `create namespace`는 건너뛴다.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

Argo CD Pod가 준비되면 `Ctrl+C`로 관찰을 끝낸다. 다른 터미널에서 웹 화면을 연다.

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

`https://localhost:8443`에서 사용자명은 `admin`이다. 초기 비밀번호는 다른 터미널에서 아래 명령으로 확인한다. 비밀번호는 저장소에 적지 않는다.

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

## Git 설정 등록

저장소 루트의 `argocd-application.yaml`은 `main`의 `guestbook/k8s`를 보게 한다. `prune`은 Git에서 삭제된 리소스를 지우고, `selfHeal`은 클러스터에서 직접 바꾼 값을 Git 상태로 돌린다.

```bash
cat argocd-application.yaml
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd
kubectl get pods
```

화면에서 `Synced`는 Git과 같다는 뜻이고 `Healthy`는 리소스가 정상이라는 뜻이다.

## Git 변경과 selfHeal 실험

이 부분은 Git 작업 트리가 깨끗할 때 한다. 현재 다른 수정이 있으면 `git status`로 먼저 확인한다. `deployment.yaml`의 `replicas: 2`를 `4`로 바꿔 PR을 만든다.

```bash
git switch main
git pull --ff-only
git switch -c study/week13-scale
nano guestbook/k8s/deployment.yaml
git diff
git add guestbook/k8s/deployment.yaml
git commit -m "week13: replicas 4"
git push -u origin study/week13-scale
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main
git pull --ff-only
SCALE_COMMIT=$(git rev-parse HEAD)
kubectl get pods -w
```

Pod가 4개가 되면 `Ctrl+C`. 클러스터만 10개로 바꾸면 Argo CD가 Git의 4개로 되돌린다.

```bash
kubectl scale deployment guestbook --replicas=10
kubectl get pods
kubectl get application -n argocd
kubectl get pods -w
```

다시 4개가 되면 `Ctrl+C`. Git에서 이전 설정으로 되돌리는 실습은 아래처럼 한다.

```bash
git switch -c study/week13-revert-scale
git revert "$SCALE_COMMIT" --no-edit
git push -u origin study/week13-revert-scale
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main
git pull --ff-only
kubectl get pods
```

`kubectl rollout undo`는 클러스터만 바꾸므로 GitOps에서는 Git의 설정을 되돌린다.

## prune 실험

임시 ConfigMap을 Git에 추가한 뒤 지워 본다. Argo CD가 먼저 만들고, 나중에는 삭제하는지 확인한다.

```bash
git switch -c study/week13-add-hello
cat > guestbook/k8s/hello.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: hello
data:
  message: hello
EOF
git add guestbook/k8s/hello.yaml
git commit -m "week13: hello ConfigMap 추가"
git push -u origin study/week13-add-hello
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main
git pull --ff-only
kubectl get cm hello
```

ConfigMap이 나타나면 삭제 PR을 만든다.

```bash
git switch -c study/week13-remove-hello
git rm guestbook/k8s/hello.yaml
git commit -m "week13: hello ConfigMap 삭제"
git push -u origin study/week13-remove-hello
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main
git pull --ff-only
kubectl get cm hello
```

마지막 `get`은 `NotFound`가 나오면 prune을 확인한 것이다.

## 새 이미지 배포

코드를 바꾸고 PR을 병합하면 12주차 Actions가 새 이미지를 게시한다. 그다음 `guestbook/k8s/deployment.yaml`의 `image:` 태그를 새 커밋 태그로 바꾸는 PR을 만든다. 이미지 게시만으로는 Argo CD가 배포하지 않는다.

```bash
gh run list --limit 5
git rev-parse --short HEAD
git switch -c study/week13-new-image
nano guestbook/k8s/deployment.yaml
git diff
git add guestbook/k8s/deployment.yaml
git commit -m "week13: 새 이미지 배포"
git push -u origin study/week13-new-image
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main
git pull --ff-only
kubectl get pods -w
```

`image:`에는 GHCR에 실제 올라간 태그를 적는다. 새 Pod가 뜨는 것을 보면 `Ctrl+C`.

## 메트릭과 로그

```bash
minikube addons enable metrics-server
kubectl get pods -n kube-system | grep metrics-server
kubectl top nodes
kubectl top pods
kubectl logs -l app=guestbook --tail=20
kubectl logs deploy/guestbook --since=5m
```

Grafana까지 확인하는 교안 실습은 Helm 설치가 필요하다. 설치 후 monitoring Pod가 준비되면 웹 화면을 연다.

```bash
sudo snap install helm --classic
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl get pods -n monitoring -w
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

`http://localhost:3000`에서 사용자명은 `admin`이고, 비밀번호는 다른 터미널에서 확인한다.

```bash
kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

부하 실험은 명령을 실행한 뒤 반드시 Pod를 지운다. 이 Pod는 터미널을 닫아도 계속 요청을 보낸다.

```bash
kubectl run load --image=busybox --restart=Never -- sh -c 'while true; do wget -q -O /dev/null http://guestbook/; done'
kubectl top pods
kubectl delete pod load
```

배포가 끝난 뒤에는 `kubectl get pods`, `kubectl top pods`, `kubectl logs`로 상태를 확인한다.
