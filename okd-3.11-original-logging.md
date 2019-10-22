* Use openshift-ansible
* Add the following into the column [OSEv3:vars] on the configuration inventory.ini.


    template_service_broker_selector={"region":"infra"}
    openshift_metrics_image_version="v3.11"
    openshift_logging_image_version="v3.11"
    openshift_logging_elasticsearch_proxy_image_version="v1.0.0"
    openshift_logging_es_nodeselector={"node-role.kubernetes.io/infra":"true"}
    openshift_logging_es_memory_limit="1Gi” # dfault use 16GB per elastic 
    logging_elasticsearch_rollout_override=false
    openshift_logging_install_logging=True
