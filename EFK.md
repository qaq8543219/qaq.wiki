# EFK
EFK 的作用是收集伺服器，作業系，資料庫，網路服務軟體產的的 events，logs，status
放進搜尋引擎中提供使用者下載分析，或是利用 kibana 做報表整理方便管理。 [AWS EFK 的介紹](https://eksworkshop.com/logging/)
* E = Elasticsearch
    * Elasticsearch 是一個數據搜索引擎
*  F = Fluentd
    * Fluentd 是資料收集中心
*  K = Kibana
    * Kibana 是分析工具

![EFK relation](https://lh3.googleusercontent.com/-d5gQhHd4ylM/WSKepoR8vPI/AAAAAAAAKyc/0BxPY3iDqEkpUttT907x5q__p1z2Cgy1wCHM/I/14943188485356.jpg)


# Deployment
* on k8s
    * [How To Set Up an Elasticsearch, Fluentd and Kibana (EFK) Logging Stack on Kubernetes](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-elasticsearch-fluentd-and-kibana-efk-logging-stack-on-kubernetes#step-2-—-creating-the-elasticsearch-statefulset)
    * [Kubernetes 純手動部署與設定 EFK](https://ithelp.ithome.com.tw/articles/10222671)
* on okd
    * [okd 3.11 original logging by ansible](https://github.com/qaq8543219/qaq/wiki/okd-3.11-安裝-original-logging(EFK))