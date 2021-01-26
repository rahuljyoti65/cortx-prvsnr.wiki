# Known issues

## Known Issue 1

**Problem:**  
  Firmware bundle upload and update functionality not working

**Symptoms and causes:**  
  * Failed to fetch update status.
  * Failed to upload firmware bundle file.
  * Failed to update the firmware

**Solution:**  
  1. Failed to fetch update status.
     1. Wait for 30 seconds, and then refresh the CORTX Manager. 
  2. Failed to upload firmware bundle file
     1. File format is incorrect. Upload the .bin file only
     1. File size is too large. The maximum allowed size is 2 GB.
     1. Check permission for /tmp/csm folder. This folder should be owned by user “csm”
  3. Failed to update the firmware
     Failure reason as per return by provisioner component. Check the csm_agent and provisioner logs.


## Known Issue 2

**Problem:**  
  Software package upload and update not working

**Symptoms and causes:**  
  * Failed to fetch update status.
  * Failed to upload firmware bundle file.
  * Failed to update the firmware

**Solution:**  
  1. Failed to fetch update status.
     1. Wait for 30 seconds, and then refresh the CORTX Manager. 
  2. Failed to upload firmware bundle file
     1. File format is incorrect. Upload .iso file only
     1. File size is too large. The maximum allowed size is 2 GB.
     1. Check permission for /tmp/csm folder. This folder should be owned by user “csm”
  3. Failed to update the firmware
     Failure reason as per return by provisioner component. Check the csm_agent and provisioner logs.


## Known Issue 3

**Problem:**  
  CORTX Manager is not working

**Symptoms and causes:**  
  * URL is incorrect.
  * csm_web service is not running.
    ```pcs resource show | grep csm-web```

**Solution:**  
  1. URL is incorrect. 
     Enter correct Mgmt_Vip, port and uri 
  2. csm_web service is not running  
     If not in active state, run the below command   
     `pcs resource enable csm-web`
  4. If problem is not solved  
     `pcs resource cleanup csm-web`


## Known Issue 4

**Problem:**  
  Capacity Dial showing to Total Space as 0.0 KB

**Symptoms and causes:**  
  * Storage details in capacity widget are incorrect

**Solution:**  
  * Wait 30 seconds, and then refresh the CORTX Manager.


## Known Issue 5

**Problem:**  
  Login failed on CORTX Manager

**Symptoms and causes:**  
  * Consul service is not running ---> Remove this
  * Admin user not created using pre-boarding
  * Wrong username or password entered
  * csm agent not running 

**Solution:**  
  Perform the following steps.  
  1. Wait 30 seconds, and then refresh the CORTX Manager.
  2. Check whether CORTX Manager admin user is created or not  
     Run the below command to check if CORTX Manager admin user is created or not  
     `/usr/bin/consul kv get -recurse cortx/base/user_collection/obj/`
  3. Check the username or password entered  
     If user forgets the password -  
       * Monitor/Manage User - Please contact administrator  
       * Admin User – Delete admin user from consul and do pre-boarding steps.  
         `/usr/bin/consul kv delete cortx/base/user_collection/obj/<admin-user-name>`


## Known Issue 6

**Problem:**  
  Alerts not coming on UI

**Symptoms and causes:**  
  ElasticSearch not running

**Solution:**  
  * Check whether Elasticsearch is running  
    `csm_test -f /opt/seagate/cortx/csm/test/test_data/args.yaml -t /opt/seagate/cortx/csm/test/plans/self_test.pln`  
  * If not active:  
    `systemctl restart elasticsearch (On both Nodes)`


## Known Issue 7

**Problem:**  
  Audit logs view/download

**Symptoms and causes:**  
  * Rsyslog not configured correct
  * Rsyslog not running

**Solution:**    
  1. Check whether rsyslog host and port are correctly configured in csm.conf  
     `csm.conf path : /etc/csm/csm.conf`
  2. Check rsyslog is running -  
     `systemctl status rsyslog`  
  3. If not active -    
     `systemctl start rsyslog`


## Known Issue 8

**Problem:**  
  After SSL Certificate is Uploaded CORTX Manager SSL Page Gets Hanged

**Symptoms and causes:**  
  * Provisioner API Fails for fetching SSL Certificates.

**Solution:**    
  There are some known scenarios where cluster goes into maintenance state and doesn't recovers from it. This happens when STONITH resources didn't came back online. To recover the cluster, it has to be done manually.
  * Manual Recovery steps:  
    1. Use the following command to get back system to normal mode.  
       `cortxcli system startup`
    2. Then check pcs status.
       If haproxy resource is in failed state then the certificate entered is invalid.
    3. Steps to recover:  
       * Remove `/opt/seagate/cortx-prvsnr/srv_user/components/misc_pkgs/ssl_certs/files/stx.pem`  
         Run  
         `$ salt "*" state.apply components.misc_pkgs.ssl_certs `
       * Restart the cluster  
         `pcs cluster stop --all & pcs cluster start --all`


## Known Issue 9

**Problem:**  
  Health Page on CORTX Manager is Blank or has No Data

**Symptoms and causes:**  
  * Schema File for Health map is not Present or File Doesn’t have enough permissions  
    `/opt/seagate/cortx_configs/healthmap/healthmap-schema.json`

**Solution:**    
  * Provide permissions to file  
    `$ chmod 777 /opt/seagate/cortx_configs/healthmap/healthmap-schema.json`


## Known Issue 10

**Problem:**  
  CLI Help Section Shows Only Support Bundle Command in Help after Login

**Symptoms and causes:**  
  * User have not ssh to the system using mgmt_vip
  * csm-agent is Down.

**Solution:**    
  Perform the following steps.
  1. Try connecting to another node to check whether the csm-agent Service is running on the other node. You can check it via command  
     `pcs resource show | grep csm-agent`
  2. If running, use csmcli on this node.
  3. If csm Backend Service is Down on both nodes you won’t be able to access the cli commands. Restart csm_agent with following command.     
     `systemctl restart csm_agent`  
     `pcs resource enable csm-agent`


## Known Issue 11

**Problem:**  
  Stats are not working or not visible or large offset in graph

**Symptoms and causes:**  
  Some of csm-agent, els-search-clone, statsd-clone, kibana resource failed

**Solution:**    
  Perform the following steps.
  1. Check `$ pcs status` to find every service is running (service: csm-agent, els-search-clone, statsd-clone, kibana)
  2. `$ pcs resource cleanup <resource>` Name which got failed
  3. Check time in cluster system and system where browser is running, they can be different timezone but UTC time must be in sync.


## Known Issue 12

**Problem:**  
  Failure to create S3 resources during registration (S3 account, IAM user, bucket)

**Symptoms and causes:**  
  S3 server is unreachable.

**Solution:**    
  1. Check if S3 server is running.  
     ```
     ps aux | grep s3
     netstat -Wnaut | grep 80
     netstat -Wnaut | grep 9080
     ``` 
  2. If it is not, stop the cluster on the complementary node and restart the cluster. That should bring the S3 server back.
     * On the complementary node    
       `pcs cluster stop`
     * On the affected node    
       `pcs cluster stop`  
       `pcs cluster start`


## Known Issue 13

**Problem:**  
  Insufficient swap space leads to unpredictable behavior of s3server

**Symptoms and causes:**  
  S3server fails to start and crashes are observed

**Solution:**    
  Ensure that the swap space is minimum 8837895 MB in cortex nodes, “free –m” will list the swap space


## Known Issue 14

**Problem:**  
  Failure to contact UDS during registration

**Symptoms and causes:**  
  UDS server is unreachable.

**Solution:**    
  * Restart uds service and check if UDS is listening on port 5000.  
    `systemctl restart uds`  
    `netstat -Wnaut | grep 5000`


## Known Issue 15

**Problem:**  
  UDS local volumes are not listed on UDX portal

**Symptoms and causes:**  
  This is due to a known bug in which uds service must be started after csm_agent.

**Solution:**    
  * Restart csm_agent and uds in that order.  
    `systemctl restart csm_agent`  
    `systemctl restart uds`


## Known Issue 16

**Problem:**  
  UDS remote volumes are not listed on UDX portal

**Symptoms and causes:**  
  Network configuration might be filtering UDS volume advertisement over multicast.

**Solution:**    
  UDS volume advertisement is conducted over UDP, multicast address 239.255.43.21, port 5125. Check if there are any network policy restrictions that might be affecting CORTX.


## Known Issue 17

**Problem:**  
  s3 endpoints points to wrong IP address in /etc/hosts file

**Symptoms and causes:**  
  After cluster ip feature is added, the s3 endpoints (s3.seagate.com sts.seagate.com iam.seagate.com sts.cloud.seagate.com) need to point to cluster ip on both the nodes but they point to data interface ip.

**Solution:**    
  1. Update /etc/hosts file on both nodes so that all s3 endpoints point to the cluster ip.
  2. Run following command on primary node to get the cluster ip:  
     ```
     $ salt 'srvnode-1' pillar.item cluster:cluster_ip | tail -1  
     172.19.222.27
     ```   
     put this cluster ip in /etc/hosts against s3 endpoints    
     ```
     $ cat /etc/hosts | grep s3  
     172.19.222.27 s3.seagate.com sts.seagate.com iam.seagate.com sts.cloud.seagate.com
     ```  


## Known Issue 18

**Problem:**  
  pcs status shows some services under Failed Resource Action

**Symptoms and causes:**  
  After the cluster is deployed successfully and all the cortx services are listed as 'started' a few services are listed uneder "Failed Resource Action".

**Solution:**    
  * They are usually harmless if the failed service(s) is(are) already in the Started state. But sometimes, if there are some problems with the cluster also – pcs resource cleanup command may help to recover:  
      1. the error(s) about failed service(s) will be cleaned up from Pacemaker’s history and  
      2. Pacemaker will try to recover/restart the failed service(s).  


## Known Issue 19

**Problem:**  
  Stonith resource configuration is not correct

**Symptoms and causes:**  
  * Pacemaker stonith resources represent fencing devices which are supposed to power off / reboot malfunctioning nodes in order to avoid data corruption.  
  * Pacemaker stonith resources have attributes intended to store fencing device configuration such as: IP address, login, password, etc. Attribute values shall correspond to actual device configuration. In case configuration changes or it was initially incorrect, pacemaker stonith resource gets disabled and can’t function properly. It is marked as “Stopped (Disabled)” in pacemaker status.  
  * Example of pcs status output indicating that stonith resource configuration may be incorrect:  
    ```
    Failed Resource Actions:
    * stonith-c1_start_0 on srvnode-2 'unknown error' (1): call=344, status=Error, exitreason='',
    last-rc-change='Wed Oct 21 17:47:34 2020', queued=0ms, exec=1992ms
    ```

**Solution:**    
  






