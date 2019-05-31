### okd 3.11 很討人厭，常常刪不掉東西
強制刪法:  

    kubectl proxy  
    oc project <namespace>  
    oc delete --all all,secret,pvc  
    oc get ns <namespace> -o json > tempfile  

    sed -i '' '/"kubernetes"/d' ./tempfile  

    curl --silent -H "Content-Type: application/json" \  
    -X PUT \  
    --data-binary @tempfile http://127.0.0.1:8001/api/v1/namespaces/<namespace>/finalize  
