## [Redis official installation steps of OpenShift](https://docs.redislabs.com/latest/platforms/openshift/)

## download redis build

    git clone https://github.com/RedisLabs/redis-enterprise-k8s-docs & cd redis-enterprise-k8s-docs

## create a namespace to use

    kubectl create ns redis # namespace used redis
    kubectl apply -f rbac.yaml -n redis
    kubectl apply -f sb_rbac.yaml -n redis
    kubectl apply -f crd.yaml -n redis

## deploy redis operator first
    
    kubectl apply -f operator.yaml -n redis
    # verify redis operator is running
    kubectl get pod -n redis 
    # NAME                                         READY   STATUS    RESTARTS   AGE
    # redis-enterprise-operator-6588648599-tsnt9   1/1     Running   0          25m

## edit redis-enterprise-cluster.yaml
    
    # persistent use false without storageclasss # enabled: <false/true>
    # uiServiceType use NodePort # <ClusterIP/LoadBalancer/NodePort>
    # nodes use 3 at least 
    # modify the limits & requests
    # for example:

    apiVersion: "app.redislabs.com/v1alpha1"
    kind: "RedisEnterpriseCluster"
    metadata:
    name: "redis-enterprise"
    spec:
    nodes: 3
    persistentSpec:
        enabled: false
        storageClassName: "gp2" # ! edit according to infrastructure
    uiServiceType: ClusterIP
    username: "admin@acme.com"
    redisEnterpriseNodeResources:
        limits:
        cpu: "2000m"
        memory: 4Gi
        requests:
        cpu: "500m"
        memory: 1Gi

## deploy redis cluster

    kubectl apply -f redis-enterprise-cluster.yaml -n redis
    # verify pods are running
    # NAME                                                READY   STATUS    RESTARTS   AGE
    # redis-enterprise-0                                  1/1     Running   0          39m
    # redis-enterprise-1                                  1/1     Running   0          36m
    # redis-enterprise-2                                  1/1     Running   0          33m
    # redis-enterprise-operator-6588648599-tsnt9          1/1     Running   0          49m
    # redis-enterprise-services-rigger-6c9576f744-kt7mk   1/1     Running   0          39m

## get the redis cluster secret

    # the example cluster names is "redis-enterprise"
    kubectl get secret redis-enterprise -n redis -o yaml
    # data:
    #   license: ""
    #   password: SDBDMktaT0U=
    #   username: YWRtaW5AYWNtZS5jb20=
    # kind: Secret
    # user is admin@acme.com
    # use base64 decode to retrieve redis ui password
[base64 decode online](https://www.base64decode.org)

## now we can build a database on the redis cluster 

    # get the ui nodeport on k8s
    kubectl get svc -n redis
    NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)                      AGE
    redis-enterprise      ClusterIP   None           <none>        9443/TCP,8001/TCP,8070/TCP   3h46m
    redis-enterprise-ui   NodePort    10.98.33.251   <none>        8443:31730/TCP               3h46m
    # login redis ui 
    # https://ip:nodeport/