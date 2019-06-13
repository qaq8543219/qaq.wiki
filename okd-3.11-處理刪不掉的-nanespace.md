
方法1，強制刪法:  

    kubectl proxy  
    oc project <namespace>  
    oc delete --all all,secret,pvc  
    oc get ns <namespace> -o json > tempfile  

    sed -i '' '/"kubernetes"/d' ./tempfile  

    curl --silent -H "Content-Type: application/json" \  
    -X PUT \  
    --data-binary @tempfile http://127.0.0.1:8001/api/v1/namespaces/<namespace>/finalize  


方法2，           
  
    oc edit ns <namespace>    

> 把 finalizers: 裡的 kubernetes 移除

    spec:    
      finalizers:    
      - kubernetes    
    status:    
      phase: Delete     

> 存檔    

    spec:    
      finalizers:    
    status:    
      phase: Delete         

