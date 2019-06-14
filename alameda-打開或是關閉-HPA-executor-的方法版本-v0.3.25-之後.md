# 打開 HPA executor    
## 改 config map   

Openshift 3.11 GUI 上 namespace alameda > Resources > Config Maps   

edit alameda-executor-config 

>    enable: **true**    

    oc -n alameda  edit configmap alameda-executor-config     

>    
    # Please edit the object below. Lines beginning with a '#' will be ignored,
    # and an empty file will abort the edit. If an error occurs while saving this file will be
    # reopened with the relevant failures.
    #
    apiVersion: v1
    data:
    config.yml: |-
        datahub:
        address: "alameda-datahub.alameda.svc"
        port: 50050
        executor:
        check-cycle: 3   # second
        expire-time: 300 # second
        enable: true
    kind: ConfigMap
    metadata:
    creationTimestamp: 2019-06-11T05:38:44Z
    name: alameda-executor-config
    namespace: alameda
    ownerReferences:
    - apiVersion: federatorai.containers.ai/v1alpha1
        blockOwnerDeletion: true
        controller: true
        kind: AlamedaService
        name: my-alamedaservice
        uid: 2bc71aea-8c0b-11e9-bc55-000c290bb307
    resourceVersion: "4650326"
    selfLink: /api/v1/namespaces/alameda/configmaps/alameda-executor-config
    uid: 2d753f48-8c0b-11e9-bc55-000c290bb307

> 存檔離開    

     :wq

## reset executor pod    
delete pod once      
namespace alameda > Pods > alameda-executor-xxxxxx-xxxx     

    oc -n alameda delete `oc get pod -n alameda -l app=alameda-executor -o name`


# 關閉 HPA executor    
## 改 config map   

Openshift 3.11 GUI 上 namespace alameda > Resources > Config Maps   

edit alameda-executor-config 

>    enable: **false**      

    oc -n alameda  edit configmap alameda-executor-config    

>       

    
    datahub:   
      address: "alameda-datahub.alameda.svc"   
      port: 50050   
    executor:   
      check-cycle: 3   # second   
      expire-time: 300 # second   
      enable: false   
    
> 存檔離開    

    :wq

## reset executor pod    
delete pod once      
namespace alameda > Pods > alameda-executor-xxxxxx-xxxx     

    oc -n alameda delete `oc get pod -n alameda -l app=alameda-executor -o name`