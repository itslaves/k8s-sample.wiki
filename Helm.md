# Helm 사용 정리

[github/helm](https://github.com/helm/helm) 참고

## Helm 설치 & 초기화

```sh
brew install kubernetes-helm
```

```sh
helm init --history-max 200
```

## Chart 설치

```sh
helm install stable/redis
```