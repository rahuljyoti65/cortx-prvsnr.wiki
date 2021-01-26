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
  In order to fix pacemaker stonith resource configuration, following approach is suggested.  
    1. Disable affected stonith resources.  
       `pcs stonith disable stonith-c1` or  
       `pcs stonith disable stonith-c2`  
        Example: 
        `pcs stonith disable stonith-c1`
    2. Update required attributes.  
       `pcs stonith <device-id> <attributes-list>`  
       Example:   
       `pcs stonith update stonith-c1 ipaddr=10.2.17.26 login=new_admin`  
    3. Verify that attributes have been updated.
       `pcs stonith show --full`
    4. Enable stonith resources.  
       `pcs stonith enable <device-id>`  
       `pcs stonith show stonith-c1` or   
       `pcs stonith show stonith-c2`  
    5. Cleanup errors to make pacemaker try affected resource again, if it wasn’t done automatically.  
       Optional step. 
       `pcs resource cleanup`  


## Known Issue 20

**Problem:**  
  After Cortx stack deployment, haproxy service fails to start.

**Symptoms and causes:**  
  After a successful deployment haproxy service fails to start.

**Solution:**    
  Restart the haproxy service on both nodes using following command, run this on primary node:  
  `salt '*' service.start haproxy`  


## Known Issue 21

**Problem:**  
  Deployment fails to setup NodeJS

**Symptoms and causes:**  
  The deploy-cortx script fails with following error while provisioning the nodejs component:  
  ```
  srvnode-1:
  ----------
  ID: Extract Node.js
  Function: archive.extracted
  Name: /opt/nodejs
  Result: False
  Comment: Error: HTTP 500: Internal Server Error reading http://nodejs.org/dist/v12.13.0/node-v12.13.0-linux-x64.tar.xz
  Started: 19:39:42.145335
  Duration: 1478.155 ms
  Changes:
  ----------
  ID: Check nodejs version
  Function: cmd.run
  Name: /opt/nodejs/node-v12.13.0-linux-x64/bin/node -v
  Result: False
  Comment: One or more requisite failed: components.misc_pkgs.nodejs.Extract Node.js
  Started: 19:39:43.624650
  Duration: 0.006 ms
  Changes: This is not completely root caused but initial investigation suggests that it happens due to intermittent network outage.
  ```

**Solution:**    
  Rerun the component again:  
  `$ salt '*' state.apply components.misc_pkgs.nodejs.teardown && salt '*' state.apply components.misc_pkgs.nodejs`  


## Known Issue 22

**Problem:**  
  Deployment fails to install Motr

**Symptoms and causes:**  
  * deployment script fails to provision motr with cpio error:  
  ```
  ID: Install MOTR 
  Function: pkg.installed
  Result: False
  Comment: Error occurred installing package(s). Additional info follows:
  errors:
  - Running scope as unit run-95141.scope.
  Loaded plugins: enabled_repos_upload, package_upload, product-id, search-
  : disabled-repos, subscription-manager
  This system is not registered with an entitlement server. You can use subscription-manager to register.
  Resolving Dependencies
  --> Running transaction check
  ---> Package cortx-motr cortx-core.x86_64 0:1.0.0-224_git71cd330a1_3.10.0_1062.el7 will be installed
  --> Finished Dependency Resolution
  Dependencies Resolved
  ================================================================================
  Package Arch Version Repository
  Size
  ========================================================
  Installing:
  cortx-motr cortx-core x86_64 1.0.0-224_git71cd330a1_3.10.0_1062.el7 cortxcore 28 M
  Transaction Summary
  ==============================================================
  Install 1 Package
  Total download size: 28 M
  Installed size: 141 M
  Downloading packages:
  Running transaction check
  Running transaction test
  Transaction test succeeded
  Running transaction
  Installing : cortx-motr cortx-core-1.0.0-224_git71cd330a1_3.10.0_1062.el7.x86_64 1/1Error unpacking rpm package cortx-core-1.0.0-224_git71cd330a1_3.10.0_1062.el7.x86_64
  error: unpacking of archive failed on file /usr/libexec/motr: cpio: rename
  Uploading Package Profile
  Verifying : cortx-motr cortx-core-1.0.0-224_git71cd330a1_3.10.0_1062.el7.x86_64 1/1
  Failed:
  cortx-motr cortx-core.x86_64 0:1.0.0-224_git71cd330a1_3.10.0_1062.el7
  Complete!
  Uploading Enabled Repositories Report
  Started: 14:10:33.628967
  Duration: 19456.695 ms
  Changes:
  ----------
  ```  
  * The error is because the rpm name of motr got changed to cortx-motr from build #1436.  
  * This occurs if the system is not freshly re-imaged.

**Solution:**    
  Delete the following file and retry again, following command does the same:    
  `$ salt '*' cmd.run "rm -rf /usr/libexec/motr*" && ./deploy-cortx --iopath-states --ha-states --ctrlpath-states`


## Known Issue 23

**Problem:**  
  deployment script fails to provision openldap on srvnode-2

**Symptoms and causes:**  
  Root cause of below issue is cluster_id miss-match across nodes:  
  ```
[INFO Apr 15 04:47 ]: Applying 'components.misc_pkgs.openldap' for srvnode-2 [98/1906]
srvnode-2:
Data failed to compile:
----------
Rendering SLS 'base:components.misc_pkgs.openldap.config.base' failed: Jinja error: Decryption failed
Traceback (most recent call last):
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 104, in _verify_signature
h.verify(data[-32:])
File "/usr/lib64/python3.6/site-packages/cryptography/hazmat/primitives/hmac.py", line 66, in verify
ctx.verify(signature)
File "/usr/lib64/python3.6/site-packages/cryptography/hazmat/backends/openssl/hmac.py", line 74, in verify
raise InvalidSignature("Signature did not match digest.")
cryptography.exceptions.InvalidSignature: Signature did not match digest.
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
File "/usr/lib/python3.6/site-packages/cortx/utils/security/cipher.py", line 49, in decrypt
decrypted = Fernet(key).decrypt(data)
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 75, in decrypt
return self._decrypt_data(data, timestamp, ttl)
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 117, in _decrypt_data
self._verify_signature(data)
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 106, in _verify_signature
raise InvalidToken
cryptography.fernet.InvalidToken
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
File "/usr/lib/python3.6/site-packages/salt/utils/templates.py", line 392, in render_jinja_tmpl
output = template.render(**decoded_context)
File "/usr/lib/python3.6/site-packages/jinja2/environment.py", line 989, in render
return self.environment.handle_exception(exc_info, True)
File "/usr/lib/python3.6/site-packages/jinja2/environment.py", line 754, in handle_exception
reraise(exc_type, exc_value, tb)
File "/usr/lib/python3.6/site-packages/jinja2/_compat.py", line 37, in reraise
raise value.with_traceback(tb)
File "<template>", line 3, in top-level template code
File "/var/cache/salt/minion/extmods/modules/lyveutil.py", line 20, in decrypt
retval = (Cipher.decrypt(cipher_key, secret.encode("utf-8"))).decode("utf-8")
File "/usr/lib/python3.6/site-packages/cortx/utils/security/cipher.py", line 51, in decrypt
raise CipherInvalidToken(f'Decryption failed')
cortx.utils.security.cipher.CipherInvalidToken: Decryption failed; line 3

Cause:
$ salt "*" grains.get cluster_id
srvnode-1:
1fc03122-d7d4-4ee4-849a-cf0a1709f46a
srvnode-2:
eb21357f-41eb-4a7b-b94e-0c48e51cbfd5
  ```

**Solution:**    
  ```
# Fix

$ cluster_id_var=$(salt-call grains.get cluster_id --output=newline_values_only); ssh srvnode-2 "sed -i 's/cluster_id:.*/cluster_id: ${cluster_id_var}/g' /etc/salt/grains"; 

salt "*" saltutil.refresh_grains
srvnode-1:
True
srvnode-2:
True

# Confirm
$ salt "*" grains.get cluster_id
srvnode-1:
1fc03122-d7d4-4ee4-849a-cf0a1709f46a
srvnode-2:
1fc03122-d7d4-4ee4-849a-cf0a1709f46a

# Reset Openldap
$ salt "*" state.apply components.misc_pkgs.openldap.teardown

# Resume Provisioner
$ sh /opt/seagate/cortx/provisioner/cli/deploy-cortx
```  


## Known Issue 24

**Problem:**  
  deploy-cortx fails during storage component while make/enable swap partition

**Symptoms and causes:**  
  Open the deploy log and check if there are any error related to swap:  
  ```
118678 ----------

ID: Make SWAP partition

Function: cmd.run

Name: mkswap -f /dev/disk/by-id/dm-name-mpatho4 && sleep 5

Result: False

Comment: Command "mkswap -f /dev/disk/by-id/dm-name-mpatho4 && sleep 5" run

Started: 06:30:15.836772

Duration: 11.086 ms

Changes:

----------

pid:

249129

retcode:

1

stderr:

/dev/disk/by-id/dm-name-mpatho4: Device or resource busy

stdout:

----------

ID: Enable swap

Function: mount.swap

Name: /dev/disk/by-id/dm-name-mpatho4

Result: False

Comment: One or more requisite failed: components.system.storage.config.Make SWAP partition

Started: 06:30:15.849606

Duration: 0.003 ms

Changes:

----------
```  
  The root cause is unknown as of now, but mostly it's due to the timing issue.  

**Solution:**    
  Even after the above error in log file the swap gets enabled most of the time. Check if the swap is enabled, if so, rerun the deployment script command.  
  Check what is the metadata device:  
  ```
provisioner pillar_get cluster

metadata_device:

- /dev/disk/by-id/dm-name-mpatho

--

metadata_device:

- /dev/disk/by-id/dm-name-mpatha

Check if SWAP is mounted on these devices

[root@smc39-m09 ~]# lsblk | grep SWAP

├─mpatho4 253:13 0 7.8T 0 part [SWAP]

├─mpatho4 253:13 0 7.8T 0 part [SWAP]

[root@smc39-m09 ~]# ssh srvnode-2 "lsblk | grep SWAP"

├─mpatha4 253:17 0 7.8T 0 part [SWAP]

├─mpatha4 253:17 0 7.8T 0 part [SWAP]

[root@smc39-m09 ~]#
  ```  
  If SWAP is mounted on the metadata device partition, you can simply ignore this error and resume provisioner.  


## Known Issue 25

**Problem:**  
  deployment script command fails during openldap.  

**Symptoms and causes:**  
  The openldap component fails, this typically happens if the deployment has previously failed with partial OpenLDAP setup.  
  The deployment script logs shows following error:  
  ```
----------

ID: Configure openldap syncprov_mod

Function: cmd.run

Name: ldapadd -Y EXTERNAL -H ldapi:/// -f /opt/seagate/cortx-prvsnr/generated_configs/ldap/syncprov_mod.ldif

Result: False

Comment: Command "ldapadd -Y EXTERNAL -H ldapi:/// -f /opt/seagate/cortx-prvsnr/generated_configs/ldap/syncprov_mod.ldif" run

Started: 02:40:20.261706

Duration: 15.513 ms

Changes:

----------

pid:

26464

retcode:

80

stderr:

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

ldap_add: Other (e.g., implementation specific) error (80)

additional info: <olcModuleLoad> handler exited with 1

stdout:

adding new entry "cn=module,cn=config"

----------
  ```

**Solution:**    
  Teardown the openldap and run deployment script again.
  ```
salt '*' state.apply components.misc_pkgs.openldap.teardown

provisioner deploy_dual
  ```







