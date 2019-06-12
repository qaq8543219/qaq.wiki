### 參考 [okd 3.11 安裝 rook ceph 0.8 RBD storageClass](https://github.com/qaq8543219/qaq/wiki/okd-3.11-安裝-rook-ceph-0.8-RBD-storageClass) 將 cluster 組起來

## kubernetes 1.14 的 storageclass 不支援 cephfs      
### 修改 filesystem.yaml  

    cd ~/rook/cluster/examples/kubernetes/ceph    
> 修改 **name: myfs** 為 **name: cephfs**   

     apiVersion: ceph.rook.io/v1beta1
     kind: Filesystem
     metadata:
       name: cephfs
       namespace: rook-ceph
      
> 其他的照舊   

### 建立 mds 的服務    

    oc apply -f filesystem.yaml    

> 確認有 mds 的服務生成，file system 叫做 cephfs    

    oc -n rook-ceph get pod     
    NAME                                    READY     STATUS      RESTARTS   AGE
    rook-ceph-mds-cephfs-65fdb4958f-fclkp   1/1       Running     0          32m
    rook-ceph-mds-cephfs-65fdb4958f-rrrs8   1/1       Running     0          32m    
    rook-ceph-mgr-a-7944d8d79b-z4cvv        1/1       Running     0          1d
    rook-ceph-mon0-mqmrr                    1/1       Running     0          1d   
    rook-ceph-osd-id-0-98c77b4dc-8vl46      1/1       Running     0          1d   
    rook-ceph-osd-prepare-h4-200-r4tlf      0/1       Completed   0          1d   

> 利用 mon 的 pod 來操作 ceph，觀察 cephfs 的狀況
    
    oc exec -it -n rook-ceph rook-ceph-mon0-mqmrr -- ceph    
    ceph> fs ls   
    name: cephfs, metadata pool: cephfs-metadata, data pools: [cephfs-data0 ]   
    
    ceph> fs status    
    Status:   
     cephfs - 0 clients   
    ======    
    +------+----------------+-------------------------+---------------+-------+-------+    
    | Rank |     State      |           MDS           |    Activity   |  dns  |  inos |    
    +------+----------------+-------------------------+---------------+-------+-------+    
    |  0   |     active     | cephfs-65fdb4958f-fclkp | Reqs:    0 /s |   10  |   12  |    
    | 0-s  | standby-replay | cephfs-65fdb4958f-rrrs8 | Evts:    0 /s |    0  |    0  |    
    +------+----------------+-------------------------+---------------+-------+-------+    
    +-----------------+----------+-------+-------+    
    |       Pool      |   type   |  used | avail |    
    +-----------------+----------+-------+-------+    
    | cephfs-metadata | metadata | 2246  | 20.8G |    
    |   cephfs-data0  |   data   |    0  | 20.8G |    
    +-----------------+----------+-------+-------+    
    
    +-------------+    
    | Standby MDS |   
    +-------------+    
    +-------------+    
    MDS version: ceph version 12.2.7 (3ec878d1e53e1aeb47a9f619c49d9e7c0aa384d5) luminous (stable)    
    ceph> exit     

### 在要使用 pv 的 namcespace 加上 ceph 的 secret     

    oc exec -it -n rook-ceph rook-ceph-mon0-mqmrr -- ceph auth get-key client.admin > secret    
    oc new-project myproject    
    oc create secret generic ceph-admin-secret --from-file=secret    
 
###  使用 pv 的 yaml 來建 pv     
> 先取得 mon 的 ip

    oc exec -it -n rook-ceph rook-ceph-mon0-mqmrr -- ceph mon stat    
    e1: 1 mons at {rook-ceph-mon0=172.30.49.174:6790/0}, election epoch 3, leader 0 rook-ceph-mon0, quorum 0 rook-ceph-mon0    

> 這台只有一個 mon0 使用的 ip 是 172.30.49.174:6790    
> monitors 只要給一個就好   
> 如果是多個就要給多個   

    # cat cephfs-pv.yaml   
    apiVersion: v1    
    kind: PersistentVolume    
    metadata:    
      name: cephfs-pv-3    
    spec:    
      storageClassName: cephfs    
      capacity:    
        storage: 1Gi    
      accessModes:    
        - ReadWriteMany    
      cephfs:    
        monitors:    
          - 172.30.49.174:6790    
        user: admin    
        secretRef:    
          name: ceph-admin-secret    
        readOnly: false    
      persistentVolumeReclaimPolicy: Recycle    

    oc apply -f cephfs-pv.yaml   
    NAME          CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM    STORAGECLASS   REASON    AGE     
    cephfs-pv-3   1Gi        RWX            Recycle          Available             cephfs                   28m     


### 利用 pvc 來使用 PV

    # cat cephfs-pv-claim.yaml    
    kind: PersistentVolumeClaim    
    apiVersion: v1    
    metadata:    
      name: cephfs-pv-claim    
    spec:    
      accessModes:    
        - ReadWriteMany    
      resources:    
        requests:    
          storage: 1Gi    
      storageClassName: cephfs    


> `oc apply -f cephfs-pv-claim.yaml`    
 
    oc get pvc     
    NAME              STATUS    VOLUME        CAPACITY   ACCESS MODES   STORAGECLASS   AGE     
    cephfs-pv-claim   Bound     cephfs-pv-3   1Gi        RWX            cephfs         4s     

   
### 參考資料
[k8s 1.14 storageclass 支援清單](https://kubernetes.io/docs/concepts/storage/storage-classes/#)     
[cephfs 第三方 provisioning 程式，給 storageclass 用的](https://github.com/kubernetes-incubator/external-storage/tree/master/ceph/cephfs/deploy)    
[kubernetes cephfs ](https://xigang.github.io/2018/05/05/cephfs/)