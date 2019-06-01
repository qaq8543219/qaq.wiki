## 安裝 spark
    oc login -u admin  
    oc new-project spark-cluster-1  
    oc project spark-cluster-1  
----
設定 oshinki-webui 使用的資源  

    oc new-app --template=oshinko-webui  

由 OKD 的 gui 登入 openshift webui  
在 project 裡進 overview 點 oshinko-webui 右邊的連結到 spark cluster 的設定頁面。  

![oshinko webui](https://github.com/qaq8543219/qaq/blob/master/szKM75o%20-%20Imgur.png)


## 安裝 apache-zeppelin
進入 oshinko-webui 同一個project 裡  

    oc project spark-cluster-1

建立 zeppelin 的 deploymentconfig  

    oc create -f https://radanalytics.io/assets/zeppelin-example/zeppelin-openshift.yaml

建立 zeppelin 的 deploymentconfig  

    oc create -f https://radanalytics.io/assets/zeppelin-example/zeppelin-openshift.yaml

產生 zeppelin 的應用  

    oc new-app --template=$namespace/apache-zeppelin-openshift \  
     --param=APPLICATION_NAME=apache-zeppelin \  
     --param=GIT_URI=https://github.com/rimolive/zeppelin-notebooks.git \  
     --param=ZEPPELIN_INTERPRETERS=md  

確認 zeppelin 的 image 有完成  

    oc logs -f bc/apache-zeppelin  

在 OKD GUI 上 apache-zepplin 右邊的連結進入，就能使用線上編寫 spark 的 job