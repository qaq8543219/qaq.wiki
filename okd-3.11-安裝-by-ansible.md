### 準備機器4台
172.31.1.1 master & compute  
172.31.1.2 compute   
172.31.1.3 compute  
172.31.1.4 compute  

### 每個 node 都要執行的東西:

    yum install -y  wget git zile nano net-tools docker-1.13.1\
				bind-utils iptables-services \
				bridge-utils bash-completion \
				kexec-tools sos psacct openssl-devel \
				httpd-tools NetworkManager \
				python-cryptography python2-pip python-devel  python-passlib \
				java-1.8.0-openjdk-headless "@Development Tools"

	yum -y install epel-release
	sed -i -e "s/^enabled=1/enabled=0/" /etc/yum.repos.d/epel.repo

	systemctl restart docker
	systemctl enable docker

	ssh-keygen -q -f ~/.ssh/id_rsa -N ""

### master上要特別執行的東西:

    yum install -y git \
                   pyOpenSSL
				   
    curl -o ansible.rpm https://releases.ansible.com/ansible/rpm/release/epel-7-x86_64/ansible-2.6.5-1.el7.ans.noarch.rpm
    yum -y --enablerepo=epel install ansible.rpm
    export VERSION=3.11
    git clone https://github.com/openshift/openshift-ansible.git
    cd openshift-ansible && git fetch && git checkout release-${VERSION}



### 每台機器都做 copy ssh key 的動作
    for IP in 1 2 3 4; do ssh-copy-id 172.31.1.$IP ; done
### 加 host 到 master 那台的 /etc/hosts
>127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
>::1         localhost localhost.localdomain localhost6 localhost6.localdomain6  
>172.31.1.1 host1 console 172.31.1.1.nip.io  
>172.31.1.2 host2  
>172.31.1.3 host3  
>172.31.1.4 host4  
### copy master 上的 hosts 到其他台 compute 上
master 的 ssh terminal 執行

    for IP in 2 3 4 ; do scp /etc/hosts root@172.31.1.${IP}:/etc/hosts ; done

### 修改 master 上的 inventoryini 檔案

>檔案格式  

    [OSEv3:children]  
    masters  
    nodes  
    etcd  
    
    [masters]  
    172.31.1.1 openshift_ip=172.31.1.1 openshift_schedulable=true
    
    [etcd]  
    172.31.1.1 openshift_ip=172.31.1.1  
    
    [nodes]  
    172.31.1.1 openshift_schedulable=true openshift_node_group_name="node-config-all-in-one"  
    172.31.1.2 openshift_node_group_name="node-config-compute"  
    172.31.1.3 openshift_node_group_name="node-config-compute"  
    172.31.1.4 openshift_node_group_name="node-config-compute"  
    
    [OSEv3:vars]  
    openshift_additional_repos=[{'id': 'centos-paas', 'name': 'centos-paas', 'baseurl'   
    :'https://buildlogs.centos.org/centos/7/paas/x86_64/openshift-origin311', 'gpgcheck' :'0', 'enabled' :'1'}]  
    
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
    logging_elasticsearch_rollout_override=false  
    osm_use_cockpit=true  
    
    openshift_metrics_install_metrics=True  
    openshift_logging_install_logging=False  
    
    openshift_master_identity_providers=[{'name': 'htpasswd_auth', 'login': 'true', 'challenge': 'true', 'kind':  
     'HTPasswdPasswordIdentityProvider'}]  
    openshift_master_htpasswd_file='/etc/origin/master/htpasswd'  
    
    openshift_public_hostname=172.31.1.1  
    openshift_master_default_subdomain=apps.172.31.1.1.nip.io  
    openshift_master_api_port=8443  

### 在 master 上利用 ansible 安裝

    mkdir -p /etc/origin/master/
    touch /etc/origin/master/htpasswd

    ansible-playbook -i inventory.ini openshift-ansible/playbooks/prerequisites.yml  
    ansible-playbook -i inventory.ini openshift-ansible/playbooks/deploy_cluster.yml  

## 建立 openshift admin 帳號

    htpasswd -b /etc/origin/master/htpasswd admin <password>
    oc login -u system:admin  
    oc adm policy add-cluster-role-to-user cluster-admin admin  

## 失敗的清除方式

    ansible-playbook -i inventory.ini openshift-ansible/playbooks/adhoc/uninstall.yml