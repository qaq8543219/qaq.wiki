## 使用 的storageClass 是 [rook-ceph-block](https://github.com/rook/rook)
## 移除 alameda with namespace alameda
### 建立檔案 alamedaservice.yaml   
> 確認一下 version 是目前使用的版本 `version: v0.3.11 `    
> 確認一下 namespace 是安裝的路徑 `namespace: alameda`    

    apiVersion: federatorai.containers.ai/v1alpha1  
    kind: AlamedaService  
      metadata:  
      name: my-alamedaservice  
      namespace: alameda  
    spec:  
      enableexecution: true  # can be 'true' or 'false'
      enablegui: true  # enable grafana
      version: v0.3.11  
      prometheusservice: 'https://prometheus-k8s.openshift-monitoring:9091'  
      storages:       
        - usage: log  
          type: pvc  
          size: 10Gi  
          storageClassName: "rook-ceph-block"  
        - usage: data  
          type: pvc  
          size: 20Gi  
          storageClassName: "rook-ceph-block"  

      
### 執行 oc 來移除 alameda 
    oc login -u admin
    oc project alameda 
    oc delete -f alamedaservice.yaml

### 確認 alamede 移掉, 如果還有就用 oc delete -n alamea <item> 來清掉
    oc get all -n alameda    
    No resources found.    
>沒清空的話可以使用 `oc -n alameda delete all --all` or `oc delete --force  --grace-period=0 project alameda`

## 修改 federatorai-operator

    oc edit deployment -n federatorai federatorai-operator

>找到 image: quay.io/prophetstor/federatorai-operator-ubi:v0.2.6  
>改版本  v0.2.7  
> image: quay.io/prophetstor/federatorai-operator-ubi:v0.2.7  
> :wq  存檔離開，就會自動換 operator 到 v0.2.7  


### 修改  alamedaservice.yaml 設定要安裝的版本，版本參考 Github prophetstor-ai/alameda-ai 上的 releases
> 改這行  `version: v0.3.11` \>
>  `version: v0.3.14`
>  存檔離開

## 重新安裝 alameda
    oc project alameda
    oc apply -f alamedaservice.yaml

> 確認 alameda 的安裝情形
> 有沒有 waring error 之類的
    oc get event -n alameda 

> 確認 pod 的執行狀況
> 都要 running
    oc get pod -n alameda

## 加上要被監測的應用，比如 alameda 自已
>建立一個 alamedascaler.yaml ,要注意 YAML 的縮排是兩個空白鍵 

    apiVersion: autoscaling.containers.ai/v1alpha1
    kind: AlamedaScaler
    metadata:
      name: test
      namespace: alameda
      labels:
        app.federator.ai/name: nginx
        app.federator.ai/part-of: wordpress
    spec:
      policy: stable > can set 'stable' or 'compact'
      # scalingTools: ["vpa", "hpa"] #  for 'vpa' and 'hpa' both
      scalingTools: ["vpa"] # for 'vpa' only 
      enableexecution: false # set 'true' or 'false' for executor  
      selector:
        matchLabels:
          app: alameda # must look at the application labels on the openshift deployment settings
      
      
> 套用 alamedascaler.yaml
    oc apply -f alamedascaler.yaml

> 確認有成功
> deploy 或是  deployment 有list

    oc get alamedascaler -n alameda test -o yaml
    oc describe alamedascaler -n alameda test

> deploymentconfigs: {} 和 deployments: {} # 都是空的，代表 alamedascaler 設定失敗  
> 通常是  matchLabels: 條件錯誤  
> 比如要給 template: nginx-example  

    matchLabels:  
      template: nginx-example  

> OR

    matchLabels:  
      app: alameda   
    
> OR

    matchLabels:  
      oshinko-type: worker  

> OR

    matchLabels:  
      rook_cluster: rook-ceph  


## 取得應用程式的 deployment or deploymentconfig

    oc get deploy -n testnamespace  
    oc get dc -n testnamespace  
>
    oc get deploy -n rook-ceph  
    NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE  
    rook-ceph-mgr-a      1         1         1            1           8d  
    rook-ceph-osd-id-0   1         1         1            1           8d  
    rook-ceph-osd-id-1   1         1         1            1           8d  
    rook-ceph-osd-id-2   1         1         1            1           8d  
    rook-ceph-osd-id-3   1         1         1            1           8d  

> 用 oc describe 看應用程式的設定檔裡的 label:  

    oc describe dc -n <namespace> <deploymentconfig>  
>或是

    oc describe deploy -n <namespace> <deploy>  

>For example:  

    oc describe deploy -n rook-ceph rook-ceph-mgr-a
    ....
    Labels:                 app=rook-ceph-mgr  
                            instance=a  
                            rook_cluster=rook-ceph  