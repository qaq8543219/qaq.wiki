### create namespaces

    kubectl create ns nginx    

### deploy nginx service into namespace nginx

    kubectl -n nginx create deployment nginx --image=nginx    

### expose nginx service port 80

    kubectl -n nginx create service nodeport nginx --tcp=80:80    

### get pod and service port 

    kubectl -n nginx get pod,svc
    NAME                         READY   STATUS    RESTARTS   AGE
    pod/nginx-666797d54c-psmzz   1/1     Running   0          11h

    NAME            TYPE       CLUSTER-IP   EXTERNAL-IP   PORT(S)        AGE
    service/nginx   NodePort   10.3.0.21    <none>        80:30451/TCP   23h

nodeport is 30451

### use curl to test nginx web page

    curl <k8s host ip>:<nodeport>
            <!DOCTYPE html>
        <html>
        <head>
        <title>Welcome to nginx!</title>
        <style>
            body {
                width: 35em;
                margin: 0 auto;
                font-family: Tahoma, Verdana, Arial, sans-serif;
            }
        </style>
        </head>
        <body>
        <h1>Welcome to nginx!</h1>
        <p>If you see this page, the nginx web server is successfully installed and
        working. Further configuration is required.</p>

        <p>For online documentation and support please refer to
        <a href="http://nginx.org/">nginx.org</a>.<br/>
        Commercial support is available at
        <a href="http://nginx.com/">nginx.com</a>.</p>

        <p><em>Thank you for using nginx.</em></p>
        </body>
        </html>