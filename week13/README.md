# 13주차 - GitOps와 모니터링

## 공부한 내용

- GitOps는 Git에 적힌 설정을 기준으로 실제 배포 상태를 맞추는 방식.
- Argo CD가 저장소의 YAML과 클러스터 상태를 비교함. 자동 동기화가 켜져 있으면 변경을 반영함.
- `selfHeal`은 직접 바꾼 클러스터 설정을 Git의 값으로 되돌리는 기능.
- `prune`은 Git에서 지운 관리 대상 리소스를 클러스터에서도 삭제하는 기능.
- `Synced`는 Git과 상태가 같다는 뜻, `Healthy`는 리소스가 정상이라는 뜻. 둘은 다른 의미.
- Prometheus는 수치를 수집하고 Grafana는 그래프로 보여줌.

## 배포 흐름

코드 수정 → PR과 머지 → Actions 검사·빌드 → GHCR 이미지 게시
→ YAML의 이미지 태그 변경과 머지 → Argo CD 반영

이미지를 GHCR에 올리는 것만으로는 배포가 안 됨.
Git의 `deployment.yaml`에 새 이미지 태그가 반영돼야 Argo CD가 변경을 감지함.

## 주요 명령어

Argo CD에 방명록이 등록된 상태에서 사용하는 조회 명령어.

```bash
kubectl get application -n argocd
kubectl get pods
kubectl logs -l app=guestbook --tail=20

minikube addons enable metrics-server
# metrics-server 준비 완료 후 사용 가능
kubectl top pods
kubectl top nodes
```

## 배포 전략

- Rolling: 조금씩 새 버전으로 교체
- Blue/Green: 새 환경을 준비하고 한 번에 전환
- Canary: 일부 사용자에게 먼저 적용
- Recreate: 기존 버전을 내리고 새 버전을 실행

## 정리

Git에는 Pod 4개로 적혀 있는데 명령어로 10개로 바꾸면, `selfHeal`이 켜진 경우 다시 4개로 돌아감.
그래서 GitOps에서는 Git에 기록된 설정을 바꾸는 것이 기준임. 이전 상태로 되돌릴 때도 `git revert`를 사용함.
메트릭은 CPU나 메모리 같은 숫자이고, 로그는 프로그램이 남긴 기록.
배포가 끝나도 사용량과 오류를 보면서 운영 상태를 확인하는 과정이 필요함.
