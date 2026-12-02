# 10주차 - 쿠버네티스 배포와 서비스

9주차는 쿠버네티스 첫 배포였고, 이번에는 YAML로 배포 설정을 관리하는 내용.

## 공부한 내용

- Deployment → ReplicaSet → Pod 순서로 연결됨. ReplicaSet이 Pod 개수를 유지함.
- Pod가 새로 만들어지면 IP가 바뀔 수 있어서 Service가 접속할 주소 역할을 함.
- label은 이름표, selector는 그 이름표로 Pod를 찾는 조건.
- `port`는 Service 포트, `targetPort`는 앱 포트, `nodePort`는 외부에서 접속할 때 쓰는 포트.
- 롤링 업데이트는 한 번에 다 바꾸지 않고 Pod를 조금씩 교체하는 방식. 롤백은 이전 버전으로 되돌리는 것.

## 주요 명령어

YAML 파일 위치는 `guestbook/k8s/`.

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get deploy,rs,pods,svc
minikube service guestbook

kubectl scale deployment guestbook --replicas=5
kubectl get pods
kubectl rollout history deployment/guestbook
kubectl rollout undo deployment/guestbook
kubectl rollout status deployment/guestbook
```

## 정리

Deployment가 관리하는 Pod는 하나를 지워도 새로 만들어서 개수를 맞춤.
`rollout history`는 배포 기록, `rollout undo`는 업데이트 전 버전으로 되돌리는 명령.
`port-forward`는 Pod 하나에 연결되기 때문에 여러 Pod로 요청이 나눠지는 것과는 다름.
명령어로 개수를 바꿔도 YAML은 그대로라서 다시 `apply`하면 파일에 적힌 개수로 돌아갈 수 있음.
