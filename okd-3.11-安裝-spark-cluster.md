    oc login -u admin  
    oc new-project spark-cluster-1  
    oc project spark-cluster-1  
----
設定 oshinki-webui 使用的資源  

    oc new-app --template=oshinko-webui  

登入 openshift webui  
![oshinko webui](https://imgur.com/szKM75o)