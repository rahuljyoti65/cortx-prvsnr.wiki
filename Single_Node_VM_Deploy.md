# Single Node VM Deploy: Hosted Repo Method

## Before You Start  
Checklist:  
1. Ensure VM has **2** attached disks.
    <details>
    <summary>Example</summary>
    <pre> $ lsblk
    NAME                                       MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
    sda                                          8:0    0   70G  0 disk
    ├─sda1                                       8:1    0    1G  0 part /boot
    └─sda2                                       8:2    0   69G  0 part
        ├─vg_sysvol-lv_root                      253:0    0   20G  0 lvm  /
        ├─vg_sysvol-lv_swap                      253:1    0    1G  0 lvm  [SWAP]
        ├─vg_sysvol-lv_var                       253:2    0   20G  0 lvm  /var
        ├─vg_sysvol-lv_log                       253:3    0    8G  0 lvm  /var/log
        ├─vg_sysvol-lv_audit                     253:4    0  256M  0 lvm  /var/log/audit
        └─vg_sysvol-lv_tmp                       253:5    0   10G  0 lvm  /tmp
    sdb                                          8:16   0   25G  0 disk
    sdc                                          8:32   0   25G  0 disk
    sr0                                         11:0    1 1024M  0 rom
    sr1 
                                            11:1    1  374K  0 rom </pre>
    </details>

2. Ensure system have valid hostname.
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

3. Ensure IP’s have assigned to all NICs e.g. eth0, eth1, eth2 , eth3 and eth4.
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

1. Set repository URL.
    ```
    CORTX_RELEASE_REPO="<URL to Cortx R1 stack release repo>"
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
    