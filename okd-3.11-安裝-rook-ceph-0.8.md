### 下載 rook repository

    git clone https://github.com/rook/rook.git  
    cd rook  
    git checkout release-0.8  

### 修改 cluster/examples/kubernetes/ceph/scc.yaml

會用到 filesystem 的 pod 所在的 service account 需加入到 scc 裡  

    ....
    users:  
    # A user needs to be added for each rook service account.  
    # This assumes running in the default sample "rook-ceph" and "rook-ceph-system" namespaces.  
    # If other namespaces or service accounts are configured, they need to be updated here.  
    - system:serviceaccount:rook-ceph-system:rook-ceph-system  
    - system:serviceaccount:rook-ceph:default  
    - system:serviceaccount:rook-ceph:rook-ceph-cluster  
    - system:serviceaccount:fed-account:default  # add example  
    - system:serviceaccount:federator-ai:default # add example  

### 修改 cluster/examples/kubernetes/ceph/operator.yaml  

> \- name: ROOK_HOSTPATH_REQUIRES_PRIVILEGED  
>    value: "true"  

### 若是 multiple node 可能須修改 cluster/examples/kubernetes/ceph/cluster.yaml  

查詢 cluster 有哪些 role 為 compute node  

    oc get nodes  
    NAME               STATUS    ROLES                  AGE       VERSION  
    openshift-master   Ready     compute,infra,master   2d        v1.11.0+d4cacc0  
    openshift-node     Ready     compute                2d        v1.11.0+d4cacc0  


### 對 compute role 的 node 貼 label
    oc label nodes {openshift-master,openshift-node} ceph-mon=enabled  
    oc label nodes {openshift-master,openshift-node} ceph-osd=enabled  
    oc label nodes openshift-master ceph-mgr=enabled # mgr 只支持一個 node 運行，這是 ceph 在 k8s 裡的限制  

### 修改 cluster/examples/kubernetes/ceph/cluster.yaml 
以下片段, 根據 node label 部屬 osd, mon, mgr 並定義要給的 disk device  

    apiVersion: ceph.rook.io/v1beta1  
    kind: Cluster  
    metadata:  
      name: rook-ceph  
      namespace: rook-ceph  
    spec:  
      # ..... other section .......... #  
      placement  
        mon:  
          nodeAffinity:  
            requiredDuringSchedulingIgnoredDuringExecution:  
              nodeSelectorTerms:  
              - matchExpressions:  
                - key: "ceph-mon"  
                  operator: In  
                  values:  
                  - enabled  
        osd:  
          nodeAffinity:  
            requiredDuringSchedulingIgnoredDuringExecution:  
              nodeSelectorTerms:  
              - matchExpressions:  
                - key: "ceph-osd"  
                  operator: In  
                  values:  
                  - enabled  
        mgr:  
          nodeAffinity:  
            requiredDuringSchedulingIgnoredDuringExecution:  
              nodeSelectorTerms:  
              - matchExpressions:  
                - key: "ceph-mgr"  
                  operator: In  
                  values:  
                  - enabled  
      # ..... other section .......... #  
      storage: # cluster level storage configuration and selection  
        useAllNodes: false  
        useAllDevices: false  
        # ..... other section .......... #  
        nodes:  
        - name: "<compute role of hostname>"  # 如果 hostname 有大寫字母要改成小寫  
          devices:  
          - name: "<device name>" # example: "sdc"  
          - name: "<device name>" # example: "sdd"  

### 佈署 rook

    cd rook/cluster/examples/kubernetes/ceph/  
    oc login -u system:admin  
    oc apply -f scc.yaml  
    oc apply -f operator.yaml  
    oc apply -f cluster.yaml  
    oc apply -f filesystem.yaml  
    oc apply -f storageclass.yaml  

### 確認 rook-ceph 的運行

    oc get pod -n rook-ceph 

### (非必要) 佈署完後可以將 storage class 設為 defaut 

    oc get storageclass  
    oc get sc  
    NAME                        PROVISIONER          AGE  
    rook-ceph-block (default)   ceph.rook.io/block   18h  
    
    oc patch storageclass rook-ceph-block -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'


### 刪除 rook-ceph

    cd rook/cluster/examples/kubernetes/ceph/  
    oc login -u system:admin  
    oc delete -f storageclass.yaml  
    oc delete -f filesystem.yaml  
    oc delete -f cluster.yaml  
    oc delete -f operator.yaml  
    oc delete -f scc.yaml  
    rm -rf /var/lib/rook  # 需對每個 compute node 做  

