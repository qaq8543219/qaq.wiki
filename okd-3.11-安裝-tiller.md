    oc login -u admin  
    oc project kube-system  
    curl -s https://storage.googleapis.com/kubernetes-helm/helm-v2.9.0-linux-amd64.tar.gz | tar xz  
    cp linux-amd64/helm /usr/local/bin   
    helm init --service-account tiller  
----
    oc process -f https://github.com/openshift/origin/raw/master/examples/helm/tiller-template.yaml \  
    -p TILLER_NAMESPACE=kube-system -p HELM_VERSION=v2.9.0 | oc create -f -  
----
測試 helm 有沒有成功  

    helm ls
----