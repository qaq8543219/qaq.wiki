# 打開 HPA executor    
## 改 config map   

Openshift 3.11 GUI 上 namespace alameda > Resources > Config Maps   

edit alameda-executor-config 

>    enable: **true**    

    oc -n alameda  edit configmap alameda-executor-config     

>    
    datahub:   
      address: "alameda-datahub.alameda.svc"   
      port: 50050   
    executor:   
      check-cycle: 3   # second   
      expire-time: 300 # second   
      enable: true   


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


## reset executor pod    
delete pod once      
namespace alameda > Pods > alameda-executor-xxxxxx-xxxx     

    oc -n alameda delete `oc get pod -n alameda -l app=alameda-executor -o name`