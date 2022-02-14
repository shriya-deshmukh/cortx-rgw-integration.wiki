Welcome to the cortx-rgw-integration wiki!
## RGW Mini-Provisioning: 

### Deployment on single node VM [DEV testing]

**1. Setup yum repo.**

 `Note: Update baseurl if you want to use a custom build number.`
 `e.g. baseurl=http://cortx-storage.colo.seagate.com/releases/cortx/rgw-build/release/76/ `

File name: **/etc/yum.repos.d/cortx-rgw.repo**
```
 [ceph]
 name=Ceph packages for cortx
 baseurl=http://cortx-storage.colo.seagate.com/releases/cortx/rgw-build/release/last_successful/cortx_iso/
 enabled=1
 priority=2
 gpgcheck=0

 [motr-dep]
 name=Motr thrid party pkg
 baseurl=http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.9.2009/last_successful_prod/3rd_party/
 enabled=1
 gpgcheck=0
 priority=2
```

**2. Install CORTX RPMs**

```
 yum install -y gcc rpm-build python3 python3-pip python3-devel python3-setuptools openssl-devel libffi-devel python3-dbus

 wget https://raw.githubusercontent.com/Seagate/cortx-utils/main/py-utils/python_requirements.ext.txt
 wget https://raw.githubusercontent.com/Seagate/cortx-utils/main/py-utils/python_requirements.txt
 pip3 install -r python_requirements.txt
 pip3 install -r python_requirements.ext.txt

 yum install -y cortx-py-utils

 yum install -y cortx-motr cortx-motr-devel

 yum install -y cortx-hare cortx-hare-debug*

 yum install -y cortx-rgw-integration
```

**3. Prepare CDF file for hctl bootstrap**
```
 cp /opt/seagate/cortx/hare/share/cfgen/examples/singlenode.yaml /tmp/singlenode.yaml
 sed "s/localhost/$(hostname)/" -i /tmp/singlenode.yaml
 sed 's/data_iface: eth./data_iface: eth0/' -i /tmp/singlenode.yaml

 # creating loop devices

 sudo mkdir -p /var/motr
 for i in {0..9}; do
     sudo dd if=/dev/zero of=/var/motr/disk$i.img bs=1M seek=9999 count=1
     sudo losetup /dev/loop$i /var/motr/disk$i.img
 done
```

**4. Bootstrap hare cluster**
```
 hctl bootstrap --mkfs /tmp/singlenode.yaml
 hctl status
```

From hctl status create sysconfig file manually, [In container env this will be created by hare during hare mini-provisioning.]
sysconfig file path : /etc/cortx/rgw/sysconfig/[machine-id]/rgw-[motr-profile-fid]
<details>
<summary>/etc/cortx/rgw/sysconfig/[machine-id]/rgw-[motr-profile-fid]</summary>
MOTR_PROFILE_FID=<motr profile fid>
MOTR_CLIENT_EP=<m0 client endpoint>
MOTR_HA_EP=<ha endpoint>
MOTR_PROCESS_FID=<m0 client fid>
MOTR_CLIENT_PORT=28071
</details>

**5. Create cluster.conf file**

cluster.conf file will be provided by the provisioner.

Create **/etc/cortx/cluster.conf** file with below content.
<details>
<summary>/etc/cortx/cluster.conf</summary>

* Update any server-node machine-id(nodes>[machine-id]) with your VM machine-id (cat /etc/machine-id).

* Add eth0 IP of VM in consul endpoints. (e.g http://consul-server.default.svc.cluster.local:8500 to http://<eth0 ip>:8500)

```
cluster:
  id: 411405bde9924c568e6c85db89b59321
  name: cortx-cluster
  storage_set:
  - durability:
      dix:
        data: '1'
        parity: '0'
        spare: '0'
      sns:
        data: '1'
        parity: '0'
        spare: '0'
    name: storage-set-1
    nodes:
    - 1bb2ead79fbf4d0b87c41219c6fa686f
    - 15cd32379a7a470ba07612ff12baa7bd
    - 6b64e8c9e0a747a0b12f5e2373cefca9
    - 97b1121f9c414cccbc6e2ed8bafecae8
  storage_set_count: 1
cortx:
  common:
    release:
      name: CORTX
      version: 2.0.0-35
    security:
      device_certificate: /etc/cortx/solution/ssl/stx.pem
      domain_certificate: /etc/cortx/solution/ssl/stx.pem
      ssl_certificate: /etc/cortx/solution/ssl/s3.seagate.com.pem
    service:
      admin: admin
      secret: gAAAAABiBhBd_2uwZhRvfCquH47-u3e-dCzDXVYHrkSK8NSLY9Uo9Mu4Eg2mywXRFj_hsI8nw_nkcPRJX7yvRcUAeWDGNuUw4g==
    setup_size: small
    setup_type: K8
    storage:
      config: /etc/cortx
      local: /etc/cortx
      log: /etc/cortx/log
      shared: /share
  csm:
    agent:
      endpoints:
      - https://cortx-io-svc:8081
    auth_admin: admin
    auth_secret: gAAAAABiBhBdcimDy75THgymEanxn2ehdQ9UUnIAigLiZ1haVfSC-GaXVOnin-fojqbHvvidojHeh4dSL15W1fhJ4hsyFoigIw==
    email_address: cortx@seagate.com
    limits:
      services:
      - cpu:
          max: 500m
          min: 250m
        memory:
          max: 256Mi
          min: 128Mi
        name: agent
    mgmt_admin: cortxadmin
    mgmt_secret: gAAAAABiBhBd8p-E1xWxlT65H3zBJjJNozvYAuNaLAnJ0YykL6Y7w395GiXUHTKlOHH42RBTmCrT99KQR2gxAT3Cb4LFWXnXaw==
  external:
    consul:
      admin: admin
      endpoints:
      - tcp://consul-server.default.svc.cluster.local:8301
      - http://consul-server.default.svc.cluster.local:8500
      secret: gAAAAABiBhBd_zvpNjNg6tUx83Jx3b5azT6iQRQwRMGRa4z9limEzCmQ8NBxNwBrsB_yxU7CAjlw25y-bHjqszE8GKxvVozi2w==
    kafka:
      admin: admin
      endpoints:
      - tcp://kafka.default.svc.cluster.local:9092
      secret: gAAAAABiBhBdqelI6X_KO_b3r5EWTlA47teitVIU3DiSgvRI4oBA3XB0IaEsh90M867nJy4RMA1zzsm3AoRacSAePCPgeJ0JAQ==
    openldap:
      admin: admin
      base_dn: dc=seagate,dc=com
      endpoints:
      - ldap://openldap-svc.default.svc.cluster.local:389
      - ssl://openldap-svc.default.svc.cluster.local:636
      secret: gAAAAABiBhBdyt_C0mQjyqcZZJJjHLJ1SAMyShDR2xa2rhaAoQ93Lzo9Q6HJcNNjvNCAm0siaJAlukCtS43KE9h7xIuL7vStTg==
      servers:
      - openldap-0.openldap-svc.default.svc.cluster.local
  ha:
    limits:
      services:
      - cpu:
          max: 500m
          min: 250m
        memory:
          max: 1Gi
          min: 128Mi
        name: fault_tolerance
      - cpu:
          max: 500m
          min: 250m
        memory:
          max: 1Gi
          min: 128Mi
        name: health_monitor
      - cpu:
          max: 500m
          min: 250m
        memory:
          max: 1Gi
          min: 128Mi
        name: k8s_monitor
  hare:
    control:
      endpoints:
      - https://motr-hax-svc:22003
    hax:
      endpoints:
      - https://motr-hax-svc:22003
      - tcp://cortx-data-headless-svc-ssc-vm-rhev4-1956:22002
      - tcp://cortx-server-headless-svc-ssc-vm-rhev4-1956:22002
      - tcp://cortx-client-headless-svc-ssc-vm-rhev4-1956:22001
    limits:
      services:
      - cpu:
          max: 500m
          min: 250m
        memory:
          max: 1Gi
          min: 128Mi
        name: hax
  motr:
    client_instances: 0
    clients:
    - endpoints:
      - tcp://cortx-server-headless-svc-ssc-vm-rhev4-1956:21001
      name: rgw
      num_instances: 1
    - endpoints:
      - tcp://cortx-client-headless-svc-ssc-vm-rhev4-1956:21001
      name: motr_client
      num_instances: 0
    confd:
      endpoints:
      - tcp://cortx-data-headless-svc-ssc-vm-rhev4-1956:22002
    interface_family: inet
    interface_type: tcp
    ios:
      endpoints:
      - tcp://cortx-data-headless-svc-ssc-vm-rhev4-1956:21001
      group_size: 1
    limits:
      services:
      - cpu:
          max: 1000m
          min: 250m
        memory:
          max: 2Gi
          min: 1Gi
        name: ios
      - cpu:
          max: 500m
          min: 250m
        memory:
          max: 512Mi
          min: 128Mi
        name: confd
    md_size: 10
    transport_type: libfab
  rgw:
    auth_admin: sgiamadmin
    auth_secret: gAAAAABiBhBdI2OiNpIihYfwpQ8njKrjO_SdPEhj5rRCJimLp3tn8F8y4pIhlyoXjtO_Ktktvkapf4QSCCPPzKKjRfZ08fUkpg==
    auth_user: auth_user
    data:
      endpoints:
      - http://cortx-io-svc:80
      - https://cortx-io-svc:443
    iam:
      endpoints:
      - https://cortx-io-svc:9443
    internal:
      endpoints:
      - http://cortx-io-svc:28049
    io_max_units: 8
    limits:
      services:
      - cpu:
          max: 1000m
          min: 250m
        memory:
          max: 1Gi
          min: 128Mi
        name: rgw_s3
    max_start_timeout: 240
    service_instances: 2
  utils:
    message_bus_backend: kafka
node:
  15cd32379a7a470ba07612ff12baa7bd:
    cluster_id: 411405bde9924c568e6c85db89b59321
    components:
    - name: utils
      version: 2.0.0-35
    - name: ha
      version: 2.0.0-35
    hostname: cortx-ha-headless-svc
    name: cortx-ha-headless-svc
    num_components: 2
    storage_set: storage-set-1
    type: ha_node
  1bb2ead79fbf4d0b87c41219c6fa686f:
    cluster_id: 411405bde9924c568e6c85db89b59321
    components:
    - name: utils
      version: 2.0.0-35
    - name: csm
      services:
      - agent
      version: 2.0.0-317
    hostname: cortx-control
    name: cortx-control
    num_components: 2
    storage_set: storage-set-1
    type: control_node
  6b64e8c9e0a747a0b12f5e2373cefca9:
    cluster_id: 411405bde9924c568e6c85db89b59321
    components:
    - name: utils
      version: 2.0.0-35
    - name: hare
      version: 2.0.0-35
    - name: rgw
      version: 17.0.0-10250.g5967fe0c818.el8
    hostname: cortx-server-headless-svc-ssc-vm-rhev4-1956
    name: cortx-server-headless-svc-ssc-vm-rhev4-1956
    num_components: 3
    provisioning:
      phase: deployment
      status: error
    storage_set: storage-set-1
    type: server_node
  97b1121f9c414cccbc6e2ed8bafecae8:
    cluster_id: 411405bde9924c568e6c85db89b59321
    components:
    - name: utils
      version: 2.0.0-35
    - name: motr
      services:
      - io
      version: 2.0.0-35
    - name: hare
      version: 2.0.0-35
    hostname: cortx-data-headless-svc-ssc-vm-rhev4-1956
    name: cortx-data-headless-svc-ssc-vm-rhev4-1956
    num_components: 3
    storage:
      cvg:
      - devices:
          data:
          - /dev/sdd
          - /dev/sde
          metadata:
          - /dev/sdc
        name: cvg-01
        type: ios
      - devices:
          data:
          - /dev/sdg
          - /dev/sdh
          metadata:
          - /dev/sdf
        name: cvg-02
        type: ios
      cvg_count: 2
    storage_set: storage-set-1
    type: data_node

```
</details>


**6. Execute RGW mini-provisioner Interface.**
```
 /opt/seagate/cortx/rgw/bin/rgw_setup post_install --config yaml:///etc/cortx/cluster.conf --services all
 /opt/seagate/cortx/rgw/bin/rgw_setup prepare --config yaml:///etc/cortx/cluster.conf --services all
 /opt/seagate/cortx/rgw/bin/rgw_setup config --config yaml:///etc/cortx/cluster.conf --services all
 /opt/seagate/cortx/rgw/bin/rgw_setup init --config yaml:///etc/cortx/cluster.conf --services all
```