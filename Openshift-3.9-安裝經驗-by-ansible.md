Openshift 3.9 by ansible
----
## 測試 2 個 node的安裝，一個 master 一個 compute
----
##  install OS: centOS 7.5 (1810) 4CPU 16GB Mem x 2
# *  On all nodes:
>設定 ip 跟 hostname

    nmtui 

### setup sshd Root login
    vi /etc/ssh/sshd_config
> 把註解 root 拿掉  
>#PermitRootLogin yes -> PermitRootLogin yes  
### stop firewall 

    systemctl stop firewalld  
    systemctl disable firewalld  

### reboot 一次機器

### 產生 ssh key 
    ssh-keygen -q -f ~/.ssh/id_rsa -N ""
    
### copy ssh key 到每個 node
    for IP in 141 142 ; do ssh-copy-id 172.31.5.${IP} ; done
    
### add hosts  to /etc/hosts

    127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
    ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
    172.31.5.141 c5-141
    172.31.5.142 c5-142
    
    
### 安裝 packages 跟 repository 

    yum -y update
    yum install -y wget git perl net-tools docker-1.13.1 bind-utils iptables-services bridge-utils openssl-devel \
        bash-completion kexec-tools sos psacct python-cryptography python2-pip python-devel python-passlib \
        java-1.8.0-openjdk-headless "@Development Tools"


    yum install -y \
        https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    
    sed -i -e "s/^enabled=1/enabled=0/" /etc/yum.repos.d/epel.repo
    
    yum install -y \
        centos-release-openshift-origin.noarch

    yum -y --enablerepo=epel install ansible pyOpenSSL
    
    yum install -y docker-1.13.1
    systemctl enable docker
    systemctl start docker
    
    yum install -y httpd-tools

----    
 # * On master node:
    mkdir -p /etc/origin/master/
    touch /etc/origin/master/htpasswd
    htpasswd -b /etc/origin/master/htpasswd admin password
    
    git clone  https://github.com/openshift/openshift-ansible
    cd   openshift-ansible/
    git checkout release-3.9
    
### 在 master 準備 ansible 的設定   

    cd openshift-ansible/   
    vi inventory.ini

> ====================================================    
> inventory.ini 的內容:    
> ====================================================    ````  

    [OSEv3:children]
    masters
    nodes
    etcd
    
    [OSEv3:vars]
    ansible_ssh_user=root
    openshift_deployment_type=origin
    deployment_type=origin
    
    openshift_disable_check=disk_availability,docker_storage,memory_availability,docker_image_availability
    openshift_clock_enabled=true
     
    openshift_master_identity_providers=[{'name': 'htpasswd_auth', 'login': 'true', 'challenge': 'true', 'kind': 
    'HTPasswdPasswordIdentityProvider', 'filename': '/etc/origin/master/htpasswd'}]
    
    containerized=True
    openshift_public_hostname=172.31.5.141
    openshift_master_default_subdomain=apps.172.31.5.141.nip.io
    openshift_master_api_port=8443
    openshift_master_console_port=8443
    os_sdn_network_plugin_name='redhat/openshift-ovs-subnet'
    
    openshift_release=v3.9
    openshift_pkg_version=-3.9.0
    openshift_image_tag=v3.9.0
    openshift_service_catalog_image_version=v3.9.0  
    template_service_broker_image_version=v3.9.0
    openshift_metrics_image_version="v3.9"
    openshift_logging_image_version="v3.9"
    openshift_logging_elasticsearch_proxy_image_version="v1.0.0"
    osm_use_cockpit=true
    openshift_metrics_install_metrics=True
    openshift_logging_install_logging=false
    
    template_service_broker_selector={"type":"infra"}
    #template_service_broker_selector={"role":"master"}
    #template_service_broker_selector={"region":"infra"}
    
    [masters]
    172.31.5.141 openshift_ip=172.31.5.141 openshift_schedulable=True
    
    [etcd]
    172.31.5.141 openshift_ip=172.31.5.141
    
    [nodes]
    172.31.5.141 openshift_schedulable=true openshift_node_group_name="master"
    172.31.5.142 openshift_node_group_name="primary"


### run installation by ansible  

    cd openshift-ansible/
    ansible-playbook -i inventory.ini playbooks/prerequisites.yml
    ansible-playbook -i inventory.ini playbooks/deploy_cluster.yml

    oc adm policy add-cluster-role-to-user cluster-admin admin