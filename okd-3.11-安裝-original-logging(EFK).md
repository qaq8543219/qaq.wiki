### Use openshift-ansible

Add the following into the the configuration inventory.ini.

    template_service_broker_selector={"region":"infra"}
    openshift_metrics_image_version="v3.11"
    openshift_logging_image_version="v3.11"
    openshift_logging_elasticsearch_proxy_image_version="v1.0.0"
    openshift_logging_es_nodeselector={"node-role.kubernetes.io/infra":"true"}
    openshift_logging_es_memory_limit="1Gi” # dfault use 16GB per elastic 
    logging_elasticsearch_rollout_override=false
    openshift_logging_install_logging=True

### Deploy EFK by ansible playbook.
    
    ansible-playbook -i inventory.ini openshift-ansible/playbooks/openshift-logging/config.yml

### The EFK pods.

    oc get pod  -n openshift-logging
    NAME                                      	READY     STATUS    RESTARTS   AGE
    logging-es-data-master-wv0z8p8j-1-dz5c4   	2/2       Running   0          	46m
    logging-fluentd-c75dr                     	1/1       Running   0          	1h
    logging-fluentd-ksml7                  	1/1       Running   0          	1h
    logging-fluentd-zctpx                     	1/1       Running   0          	1h
    logging-kibana-1-k598v                    	2/2       Running   0          	1h

### get the url link

    oc get route -n openShift-logging
    NAME             HOST/PORT                         PATH      SERVICES         PORT      TERMINATION          WILDCARD
    logging-kibana   kibana.apps.172.31.4.115.nip.io             logging-kibana   <all>     reencrypt/Redirect   None
### Remove EFK by ansible playbook.

    ansible-playbook -i inventory.ini openshift-ansible/playbooks/openshift-logging/config.yml \
    -e openshift_logging_install_logging=False

### 完整的 inventory.ini

    [OSEv3:children]
    masters
    nodes
    etcd

    [masters]
    172.31.4.115 openshift_ip=172.31.4.115 openshift_schedulable=true

    [etcd]
    172.31.4.115 openshift_ip=172.31.4.115

    [nodes]
    172.31.4.115 openshift_schedulable=true openshift_node_group_name="node-config-all-in-one"
    172.31.4.116 openshift_node_group_name="node-config-compute"
    172.31.4.117 openshift_node_group_name="node-config-compute”

    [OSEv3:vars]
    openshift_additional_repos=[{'id': 'centos-paas', 'name': 'centos-paas', 'baseurl': 'https://buildlogs.centos.org/centos/7/paas/x86_64/openshift-origin311', 'gpgcheck' :'0', 'enabled' :'1'}]

    ansible_ssh_user=root
    enable_excluders=False
    enable_docker_excluder=False
    ansible_service_broker_install=False


    containerized=True
    os_sdn_network_plugin_name='redhat/openshift-ovs-subnet'
    openshift_disable_check=disk_availability,docker_storage,memory_availability,docker_image_availability

    deployment_type=origin
    openshift_deployment_type=origin

    template_service_broker_selector={"region":"infra"}
    openshift_metrics_image_version="v3.11"
    openshift_logging_image_version="v3.11"
    openshift_logging_elasticsearch_proxy_image_version="v1.0.0"
    openshift_logging_es_nodeselector={"node-role.kubernetes.io/infra":"true"}
    openshift_logging_es_memory_limit="1Gi"
    logging_elasticsearch_rollout_override=false
    openshift_logging_install_logging=True
    osm_use_cockpit=true

    openshift_metrics_install_metrics=True

    openshift_master_identity_providers=[{'name': 'htpasswd_auth', 'login': 'true', 'challenge': 'true', 'kind': 'HTPasswdPasswordIdentityProvider'}]
    openshift_master_htpasswd_file='/etc/origin/master/htpasswd'

    openshift_public_hostname=172.31.4.115
    openshift_master_default_subdomain=apps.172.31.4.115.nip.io
    openshift_master_api_port=8443

