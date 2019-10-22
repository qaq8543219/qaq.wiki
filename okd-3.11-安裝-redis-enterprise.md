### 參考這個網頁  
https://docs.redislabs.com/latest/platforms/openshift/

### 下載 redis 的  git

    git clone https://github.com/RedisLabs/redis-enterprise-k8s-docs
    cd redis-enterprise-k8s-docs

### OC only - login oc 

    oc login https://your-cluster.acme.com –token=your$login$token

### 建一個 namespace

    oc new-project <your project name>

### 或是 k8s 上用 kubectl create ns <your project name>
### OC only - 或是 login 進已有的 namespace oc project <your project name>

    kubectl create ns redis # 這裡用 redis 當 namespace

### OC only - apply scc 

    oc apply -f scc.yaml

### OC only - bind the scc to your project
    
    oc adm policy add-scc-to-group \
    redis-enterprise-scc  system:serviceaccounts:your_project_name

### rbac.yaml

    kubectl apply -f rbac.yaml -n redis

### deploying a service broker, also apply the sb_rbac.yaml file.

    kubectl apply -f sb_rbac.yaml -n redis

### applies crd.yaml, creating a CustomResourceDefinition

    kubectl apply -f crd.yaml -n redis

### operator.yaml

    kubectl apply -f operator.yaml -n redis

### verify redis operator is running 

    NAME                                         READY   STATUS    RESTARTS   AGE
    redis-enterprise-operator-6588648599-tsnt9   1/1     Running   0          25m

### 修改 redis-enterprise-cluster.yaml

persistent 設成 false 不用 storageclasss # enabled: <false/true>

uiServiceType 改成用 NodePort # <ClusterIP/LoadBalancer/NodePort>

nodes 至少是 3

limits 和 requests 設定至適當

範例:

    apiVersion: "app.redislabs.com/v1alpha1"
    kind: "RedisEnterpriseCluster"
    metadata:
    name: "redis-enterprise"
    spec:
    nodes: 3
    persistentSpec:
        enabled: false
        storageClassName: "gp2" # ! edit according to infrastructure
    uiServiceType: NodePort
    username: "admin@acme.com"
    redisEnterpriseNodeResources:
        limits:
        cpu: "2000m"
        memory: 4Gi
        requests:
        cpu: "500m"
        memory: 1Gi

### 建立 redis cluster

    kubectl apply -f redis-enterprise-cluster.yaml -n redis

### verify pods are running
    NAME                                                READY   STATUS    RESTARTS   AGE
    redis-enterprise-0                                  1/1     Running   0          39m
    redis-enterprise-1                                  1/1     Running   0          36m
    redis-enterprise-2                                  1/1     Running   0          33m
    redis-enterprise-operator-6588648599-tsnt9          1/1     Running   0          49m
    redis-enterprise-services-rigger-6c9576f744-kt7mk   1/1     Running   0          39m

# 拿到帳密的 secret

    kubectl get secret redis-enterprise -n redis -o yaml
    data:
    license: ""
    password: SDBDMktaT0U=
    username: YWRtaW5AYWNtZS5jb20=
    kind: Secret

### 要用 base64 decode user 和 password

線上的 base64 decode
https://www.base64decode.org

### 從 redis ui 上 建一個 db 

login redis ui 
https://ip:nodeport/

    curl https://172.31.11.165:30263



### redis 測試工具

Redis 自帶了一個叫 redis-benchmark 的工具來模擬 N 個客戶端同時發出 M 個請求。 （類似於 Apache ab 程式）。你可以使用 redis-benchmark -h 來檢視基準引數。

### redis-benchmark

redis-benchmark -h 172.30.38.248 -p 15920 -t set,lpush -n 200000 -P 4 -l

## 效能測試參數的用法

-p host port

-t test test type

-n test session 

-P pipe number

-l long time test without stop

-r random test db keys

### 一些 benchmark 範例
    ./redis-benchmark -h 172.30.38.248 -p 15920 -t set -r 100000 -n 1000000 -P 16 #  測試 set
    ./redis-benchmark -h 172.30.38.248 -p 15920 -t set -r 100000 -n 1000000 -P 16 -l #  測試 set
    ./redis-benchmark -h 172.30.38.248 -p 15920 -t set -r 100000 -n 1000000 -P 16 -d 8