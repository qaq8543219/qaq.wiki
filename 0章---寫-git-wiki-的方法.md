[git wiki 更完整的教學](https://lpd-ios.github.io/2017/07/11/GitHub-Wiki-Introduction/)

# * 用 # 號來設定標題  
`# 大標題`    
樣式:  
# 大標題  
`## 中標題`  
## 中標題  

`### 小標題`  
## 小標題  

`#### 小小標題`  
#### 小小標題  

# * 用最後的空兩格來斷行  

`第一行[空白][空白]`  
`第二行`  
第一行沒空白就會接上 
第二行  
樣式:  
第一行  
第二行 

# * 利用空一行的方式來斷行，可以用來寫程式方塊  
第一行  
[空行]  
第二行  
樣式:  
第一行

第二行


# * 利用空白四格來寫程式方塊  
[空行]  
[空白][空白][空白][空白]oc get pod -n openshift-console[空白][空白]    
[空白][空白][空白][空白]NAME                      READY     STATUS    RESTARTS   AGE[空白][空白]  
[空白][空白][空白][空白]console-98b566898-xd6mw   1/1       Running   0          57m[空白][空白]  
[空行]  
樣式:  

    oc get pod -n openshift-console  
    NAME                      READY     STATUS    RESTARTS   AGE  
    console-98b566898-xd6mw   1/1       Running   0          57m  
    
# * 利用>來產生文字方塊
\>文字[空白][空白]  
\>方塊[空白][空白]  
樣式:  
>文字  
>方塊  

# * 利用 \`\`來產生文字混合指令
編輯YAML檔用\`vi vol.yaml \`來修改 pv 的設定  
樣式:  
編輯YAML檔用`vi vol.yaml `來修改 pv 的設定

# * 利用 http://\<\> 或是 https://\<\>來產生連結
http:\/\/github.com/qaq8543219/qaq/wiki  
樣式:  
http://github.com/qaq8543219/qaq/wiki  

# * 插圖  
第一步，把圖拖上 [github](https://github.com/qaq8543219/qaq)  
第二步，引用的方法
`![說明](/path/to/img.jpg)`   
![圖](https://github.com/qaq8543219/qaq/blob/master/IMG_7335.jpg)