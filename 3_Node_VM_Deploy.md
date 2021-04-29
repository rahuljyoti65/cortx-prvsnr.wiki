# 3 Node VM Deploy: Hosted Repo Method

## Before You Start  
Checklist:  

>Note: Perform the below mentioned checklist on all the 3 nodes

1. Ensure VM has atleast **6** attached disks.
    <details>
    <summary>Example</summary>
    <pre> $ lsblk
    NAME                   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
    sda                      8:0    0   70G  0 disk
    ├─sda1                   8:1    0    1G  0 part /boot
    └─sda2                   8:2    0   69G  0 part
    ├─vg_sysvol-lv_root    253:0    0   20G  0 lvm  /
    ├─vg_sysvol-lv_swap    253:1    0    1G  0 lvm  [SWAP]
    ├─vg_sysvol-lv_var     253:2    0   20G  0 lvm  /var
    ├─vg_sysvol-lv_log     253:3    0    8G  0 lvm  /var/log
    ├─vg_sysvol-lv_audit   253:4    0  256M  0 lvm  /var/log/audit
    └─vg_sysvol-lv_tmp     253:5    0   10G  0 lvm  /tmp
    sdb                      8:16   0   25G  0 disk
    sdc                      8:32   0   25G  0 disk
    sdd                      8:48   0   25G  0 disk
    sde                      8:64   0   25G  0 disk
    sdf                      8:80   0   25G  0 disk
    sdg                      8:96   0   25G  0 disk
    sr0                     11:0    1 1024M  0 rom
    sr1                     11:1    1  374K  0 rom </pre>
    </details>

2. Ensure system have valid hostname and they are accessible (i.e ping)  
    <details>
    <summary>Example</summary>
    <pre> $ ping ssc-vm-c-057.colo.seagate.com
    PING ssc-vm-c-057.colo.seagate.com (10.230.250.123) 56(84) bytes of data.
    64 bytes from node1 (10.230.250.123): icmp_seq=1 ttl=64 time=0.045 ms
    64 bytes from node1 (10.230.250.123): icmp_seq=2 ttl=64 time=0.059 ms
    64 bytes from node1 (10.230.250.123): icmp_seq=3 ttl=64 time=0.052 ms
    ^C
    --- ssc-vm-c-057.colo.seagate.com ping statistics ---
    3 packets transmitted, 3 received, 0% packet loss, time 1999ms
    rtt min/avg/max/mdev = 0.045/0.052/0.059/0.005 ms </pre>
    </details>

3. Ensure IP’s have assigned to all NICs e.g. eth0, eth1, eth2 , eth3 and eth4  
    <details>
    <summary>Example</summary>
    <pre> $ ip a | grep eth
    2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether 56:6f:20:19:02:9a brd ff:ff:ff:ff:ff:ff
        inet 10.230.246.51/20 brd 10.230.255.255 scope global dynamic eth0
    3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
        link/ether 56:6f:20:19:02:b6 brd ff:ff:ff:ff:ff:ff
        inet 192.168.63.210/19 brd 192.168.63.255 scope global dynamic eth1
    4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
        link/ether 56:6f:20:19:02:bf brd ff:ff:ff:ff:ff:ff
        inet 192.168.63.209/19 brd 192.168.63.255 scope global noprefixroute dynamic eth2
    5: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
        link/ether 56:6f:20:19:02:c0 brd ff:ff:ff:ff:ff:ff
        inet 192.168.95.232/19 brd 192.168.95.255 scope global noprefixroute dynamic eth3
    6: eth4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
        link/ether 56:6f:20:19:02:c1 brd ff:ff:ff:ff:ff:ff
        inet 192.168.95.231/19 brd 192.168.95.255 scope global dynamic eth4 </pre>
    </details>

4. Set root user password on the node.
    <details>
    <summary>Example</summary>
    <pre>$ sudo passwd root</pre>
    </details>

## Pre-requisite:  

> Perform these steps on only primary node.

1. Set repository URL.
    ```
    CORTX_RELEASE_REPO="<URL to Cortx R2 stack release repo>"
    ```
    <details>
    <summary>Example</summary>
    <pre>CORTX_RELEASE_REPO=http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful_prod/</pre>
    </details>

2. Install Provisioner API and requisite packages.
    ```
    yum install -y yum-utils
    yum-config-manager --add-repo "${CORTX_RELEASE_REPO}/3rd_party/"
    yum-config-manager --add-repo "${CORTX_RELEASE_REPO}/cortx_iso/"

    cat <<EOF >/etc/pip.conf
    [global]
    timeout: 60
    index-url: $CORTX_RELEASE_REPO/python_deps/
    trusted-host: $(echo $CORTX_RELEASE_REPO | awk -F '/' '{print $3}')
    EOF

    # Cortx Pre-requisites
    yum install --nogpgcheck -y java-1.8.0-openjdk-headless
    yum install --nogpgcheck -y python3 cortx-prereq sshpass

    # Pre-reqs for Provisioner
    yum install --nogpgcheck -y python36-m2crypto salt salt-master salt-minion

    # Provisioner API
    yum install --nogpgcheck -y python36-cortx-prvsnr

    # Cleanup temporary repos
    rm -rf /etc/yum.repos.d/*3rd_party*.repo
    rm -rf /etc/yum.repos.d/*cortx_iso*.repo
    yum clean all
    rm -rf /var/cache/yum/
    rm -rf /etc/pip.conf
    ```
    
3. Verify provisioner version (0.36.0 and above)
   ```
   provisioner --version
   ```

## VM Deployment Steps

> Execute these deployment steps on only primary node.

1. **Create config.ini file to some location**  
    
   >IMPORTANT NOTE: Please check every details in this file correctly according to your node. Verify interface names are correct as per your node

   Refer sample config.ini and update the required details as per the system.
   ```
   vi ~/config.ini
   ```

   Sample config.ini for single node VM
    ```
    [srvnode_default]
    network.data.private_interfaces=eth3,eth4
    network.data.public_interfaces=eth1,eth2
    network.mgmt.interfaces=eth0
    bmc.user=None
    bmc.secret=None
    storage.cvg.0.data_devices=/dev/sdc,/dev/sdd,/dev/sde,/dev/sdf,/dev/sdg
    storage.cvg.0.metadata_devices=/dev/sdb
    network.data.private_ip=None

    [srvnode-1]
    hostname=srvnode-1.localdomain
    roles=primary,openldap_server

    [srvnode-2]
    hostname=srvnode-2.localdomain
    roles=primary,openldap_server

    [srvnode-3]
    hostname=srvnode-3.localdomain
    roles=primary,openldap_server

    [enclosure_default]
    type=virtual

    [enclosure-1]

    [enclosure-2]

    [enclosure-3]
    ```


2. **Bootstrap Cortx** 
    ```
    provisioner setup_provisioner --logfile \
    --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm \
    --config-path ~/config.ini --ha \
    --dist-type bundle \
    --target-build ${CORTX_RELEASE_REPO} \
    srvnode-1:<fqdn:primary_hostname> \
    srvnode-2:<fqdn:secondary_hostname> \
    srvnode-3:<fqdn:secondary_hostname>
    ```
   
   **NOTE:**
   - target-build should be link to base url for hosted 3rd_party and cortx_iso repos
   - For --target_build use builds from below url based on OS:
   centos-7.8.2003: <build_url>/centos-7.8.2003/ OR Contact Cortx RE team for latest URL.
   - This command will ask for each node's root password during initial cluster setup. This is one time activity required to setup passwordless ssh across nodes.  

3. **Prepare Pillar Data**  
   Update data from config.ini into Salt pillar. Export pillar data to provisioner_cluster.json
    ```
    provisioner configure_setup ./config.ini 1
    salt-call state.apply components.system.config.pillar_encrypt
    provisioner confstore_export
    ```  

4. **Bootstrap validation**  
    ```
    salt '*' test.ping  
    salt "*" service.stop puppet
    salt "*" service.disable puppet
    salt '*' pillar.get release  
    salt '*' grains.get node_id  
    salt '*' grains.get cluster_id  
    salt '*' grains.get roles
    ```

5. **Non Cortx group: System and 3rd party software deployment**
   - System components:
     ```
     provisioner deploy_vm --setup-type 3_node --states system
     ```
   - 3rd party components:
     ```
     provisioner deploy_vm --setup-type 3_node --states prereq
     ```

6. **Cortx group: utils, iopath and control path deployment**
   - utils component:
     ```
     provisioner deploy_vm --setup-type 3_node --states utils
     ```
   - iopath components:
     ```
     provisioner deploy_vm --setup-type single --states iopath
     ```
   - controlpath components:
     ```
     provisioner deploy_vm --setup-type single --states controlpath
     ```

7. **Cortx group: HA**
   - ha components:
     ```
     provisioner deploy_vm --setup-type 3_node --states ha
     ```

8. **Start Cortx cluster**
    ```
    cortx cluster start
    ```


## **Verify cluster status**  
    pcs status
    hctl status

    