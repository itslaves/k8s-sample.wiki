# Helm 사용 정리

[github/helm](https://github.com/helm/helm) 참고

## Helm 설치 & 초기화

```sh
$ brew install kubernetes-helm
```

```sh
$ helm init --history-max 200
```

## Chart 설치

### Redis

https://github.com/helm/charts/blob/master/stable/redis

```sh
$ helm install --name itslaves-redis [--values values.yaml] stable/redis
```
https://github.com/helm/charts/tree/master/stable/redis#configuration

### ElasticSearch

https://github.com/helm/charts/tree/master/stable/elasticsearch

```sh
$ helm install --name itslaves-es stable/elasticsearch
```

https://github.com/helm/charts/tree/master/stable/elasticsearch#configuration