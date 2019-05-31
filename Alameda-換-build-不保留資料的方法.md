## 使用 的storageClass 是 [rook-ceph-block](https://github.com/rook/rook)
## 1. 移除 alameda with namespace alameda
## 建立檔案 alamedaservice.yaml 
    apiVersion: federatorai.containers.ai/v1alpha1  
    kind: AlamedaService  
      metadata:  
      name: my-alamedaservice  
      namespace: alameda  
    spec:  
      enableexecution: true  
      enablegui: true  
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

      
## 2. 執行 oc 來移除 alameda 
    oc login -u admin
    oc project alameda 
    oc delete -f alamedaservice.yaml

## 確認 alamede 移掉, 如果還有就用 oc delete -n alamea <item> 來清掉
    oc get all -n alameda    
    No resources found.


## 3. 修改 federatorai-operator

    oc edit deployment -n federatorai federatorai-operator

>找到 image: quay.io/prophetstor/federatorai-operator-ubi:v0.2.6  
>改版本  v0.2.7  
> image: quay.io/prophetstor/federatorai-operator-ubi:v0.2.7  
> :wq  存檔離開，就會自動換 operator 到 v0.2.7  


## 4. 修改  alamedaservice.yaml 
> 改這行  `version: v0.3.11`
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

## 5. 加上要被監測的應用，比如 alameda 自已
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
> 看看 deploy 或是  deployment 有東西

    oc get alamedascaler -n alameda test -o yaml
    oc describe alamedascaler -n alameda test

> deploymentconfigs: {} 和 deployments: {} 都是空的，代表 alamedascaler 設定失敗  
> 通常是  matchLabels: 條件錯誤  
> 比如要給 template: nginx-example  
> 或是 app: alameda  
> 或是 oshinko-type: worker  
> 用 oc describe 看應用程式的設定檔裡的 label:  

    oc describe dc -n <namespace> <deploymentconfig>

>或 oc describe deploy -n <namespace> <deploy>