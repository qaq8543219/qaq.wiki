## 安裝 spark
    oc login -u admin  
    oc new-project spark-cluster-1  
    oc project spark-cluster-1  
----
設定 oshinki-webui 使用的資源  

    oc new-app --template=oshinko-webui  

由 OKD 的 gui 登入 openshift webui  
在 project 裡進 overview 點 oshinko-webui 右邊的連結到 spark cluster 的設定頁面。  

[oshinko webui](https://imgur.com/szKM75o)


## 安裝 apache-zeppelin
進入 oshinko-webui 同一個project 裡  
    oc project spark-cluster-1