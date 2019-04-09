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
$ helm install --name itslaves-redis stable/redis
NAME:   itslaves-redis
LAST DEPLOYED: Sun Apr  7 21:29:20 2019
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME                   DATA  AGE
itslaves-redis         3     1s
itslaves-redis-health  3     1s

==> v1/Pod(related)
NAME                                   READY  STATUS             RESTARTS  AGE
itslaves-redis-master-0                0/1    Pending            0         0s
itslaves-redis-slave-7c888c69d7-qr92k  0/1    ContainerCreating  0         0s

==> v1/Secret
NAME            TYPE    DATA  AGE
itslaves-redis  Opaque  1     1s

==> v1/Service
NAME                   TYPE       CLUSTER-IP     EXTERNAL-IP  PORT(S)   AGE
itslaves-redis-master  ClusterIP  10.109.185.47  <none>       6379/TCP  1s
itslaves-redis-slave   ClusterIP  10.97.205.2    <none>       6379/TCP  0s

==> v1beta1/Deployment
NAME                  READY  UP-TO-DATE  AVAILABLE  AGE
itslaves-redis-slave  0/1    1           0          0s

==> v1beta2/StatefulSet
NAME                   READY  AGE
itslaves-redis-master  0/1    0s


NOTES:
** Please be patient while the chart is being deployed **
Redis can be accessed via port 6379 on the following DNS names from within your cluster:

itslaves-redis-master.default.svc.cluster.local for read/write operations
itslaves-redis-slave.default.svc.cluster.local for read-only operations


To get your password run:

    export REDIS_PASSWORD=$(kubectl get secret --namespace default itslaves-redis -o jsonpath="{.data.redis-password}" | base64 --decode)

To connect to your Redis server:

1. Run a Redis pod that you can use as a client:

   kubectl run --namespace default itslaves-redis-client --rm --tty -i --restart='Never' \
    --env REDIS_PASSWORD=$REDIS_PASSWORD \
   --image docker.io/bitnami/redis:4.0.14 -- bash

2. Connect using the Redis CLI:
   redis-cli -h itslaves-redis-master -a $REDIS_PASSWORD
   redis-cli -h itslaves-redis-slave -a $REDIS_PASSWORD

To connect to your database from outside the cluster execute the following commands:

    kubectl port-forward --namespace default svc/itslaves-redis 6379:6379 &
    redis-cli -h 127.0.0.1 -p 6379 -a $REDIS_PASSWORD
```
https://github.com/helm/charts/tree/master/stable/redis#configuration

### ElasticSearch

공홈꺼 참고하기 : https://github.com/elastic/helm-charts/blob/master/elasticsearch/examples/docker-for-mac/values.yaml

https://github.com/helm/charts/tree/master/stable/elasticsearch

```sh
$ helm install --name itslaves-es stable/elasticsearch
NAME:   itslaves-es
LAST DEPLOYED: Sun Apr  7 22:14:12 2019
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME                            DATA  AGE
itslaves-es-elasticsearch       4     0s
itslaves-es-elasticsearch-test  1     0s

==> v1/Pod(related)
NAME                                               READY  STATUS    RESTARTS  AGE
itslaves-es-elasticsearch-client-85bcdfbb6b-gf97r  0/1    Init:0/1  0         0s
itslaves-es-elasticsearch-client-85bcdfbb6b-ssts7  0/1    Init:0/1  0         0s
itslaves-es-elasticsearch-data-0                   0/1    Pending   0         0s
itslaves-es-elasticsearch-master-0                 0/1    Pending   0         0s

==> v1/Service
NAME                                 TYPE       CLUSTER-IP     EXTERNAL-IP  PORT(S)   AGE
itslaves-es-elasticsearch-client     ClusterIP  10.104.56.159  <none>       9200/TCP  0s
itslaves-es-elasticsearch-discovery  ClusterIP  None           <none>       9300/TCP  0s

==> v1/ServiceAccount
NAME                              SECRETS  AGE
itslaves-es-elasticsearch-client  1        0s
itslaves-es-elasticsearch-data    1        0s
itslaves-es-elasticsearch-master  1        0s

==> v1beta1/Deployment
NAME                              READY  UP-TO-DATE  AVAILABLE  AGE
itslaves-es-elasticsearch-client  0/2    2           0          0s

==> v1beta1/StatefulSet
NAME                              READY  AGE
itslaves-es-elasticsearch-data    0/2    0s
itslaves-es-elasticsearch-master  0/3    0s


NOTES:
The elasticsearch cluster has been installed.

Elasticsearch can be accessed:

  * Within your cluster, at the following DNS name at port 9200:

    itslaves-es-elasticsearch-client.default.svc

  * From outside the cluster, run these commands in the same shell:

    export POD_NAME=$(kubectl get pods --namespace default -l "app=elasticsearch,component=client,release=itslaves-es" -o jsonpath="{.items[0].metadata.name}")
    echo "Visit http://127.0.0.1:9200 to use Elasticsearch"
    kubectl port-forward --namespace default $POD_NAME 9200:9200
```

https://github.com/helm/charts/tree/master/stable/elasticsearch#configuration