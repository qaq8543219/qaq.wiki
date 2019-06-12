reference:    
http://www.mastertheboss.com/soa-cloud/openshift/running-tomcat-docker-image-on-openshift    

方法:
> 建一個新的 project `test`, 選 `deploy image`    

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.25.47.png)

> image name 填上 `tomcat:latest`, 右邊的搜尋按下去。

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.26.12.png)

> `Deploy` 之後就可以 `colse`

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.26.42.png)

> 到 `monitoring` 等 pod 建立，並且 `running`    

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.27.32.png)

> 將 `replica` 設成 `3`

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.29.38.png)

> 到 `Overview` 上 create route

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.29.50.png)

> 右上角的連結可以測試 tomcat 網頁的建立    

![](https://github.com/qaq8543219/qaq/blob/master/tomcat/螢幕快照%202019-06-13%2001.30.01.png)    


### 完成， have fun!






