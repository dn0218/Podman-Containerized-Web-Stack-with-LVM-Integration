# 📖 Step-by-Step Implementation
## Setup Storage Provisioning (LVM)
We utilize LVM to ensure the logging partition can be independently scaled without affecting the OS or Application layers.
```bash
[danny@rhel web_project]$ sudo vgs vg_test
  VG      #PV #LV #SN Attr   VSize VFree
  vg_test   2   1   0 wz--n- 9.99g 6.99g
[danny@rhel web_project]$ sudo lvcreate -L 1G -n lv_container_logs vg_test
  Logical volume "lv_container_logs" created.
[danny@rhel web_project]$ sudo mkfs.xfs /dev/vg_test/lv_container_logs
meta-data=/dev/vg_test/lv_container_logs isize=512    agcount=4, agsize=65536 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=0
data     =                       bsize=4096   blocks=262144, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
[danny@rhel web_project]$ sudo mkdir -p /var/log/container_nginx
[danny@rhel web_project]$ sudo mount /dev/vg_test/lv_container_logs /var/log/container_nginx
[danny@rhel web_project]$ sudo chown danny:danny /var/log/container_nginx
```

## 1. Install Podman
```bash
[danny@rhel ~]$ sudo dnf install -y podman
```
## 2. Custom Image Building
Instead of using a generic image, we bake our static content into a custom image for consistency.

Containerfile:
```bash
FROM nginx:latest
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

Build Command:
```bash
[danny@rhel web_project]$ podman build -t my-custom-nginx:v1 .
STEP 1/3: FROM nginx:latest
STEP 2/3: COPY ./html /usr/share/nginx/html
--> 445953457414
STEP 3/3: EXPOSE 80
COMMIT my-custom-nginx:v1
--> d24e9e982eab
Successfully tagged localhost/my-custom-nginx:v1
d24e9e982eab2e527cd3607e1319430386b74669641cc3139593766c83bbe8cd
```
## 3. Deployment with Security Context
```bash
[danny@rhel web_project]$ podman run -d \
  --name nginx-lvm-logs \
  -p 8083:80 \
  -v /var/log/container_nginx:/var/log/nginx:Z \
  my-custom-nginx:v1
2262eee6c70a4c2578b3609a50d5b70dbb81e200db3a67dfe3f2c28fd08085a9
```
Note: The :Z flag is critical on RHEL/Fedora systems to automatically relabel the SELinux context so the container can write to the LVM mount.

## 📊 Validation
Verify that Nginx is successfully writing logs to the dedicated LVM volume:
```bash
[danny@rhel web_project]$ ls -l /var/log/container_nginx
total 4
-rw-r--r--. 1 danny danny   0 Apr  1 15:29 access.log
-rw-r--r--. 1 danny danny 505 Apr  1 15:29 error.log
```

<img width="1596" height="307" alt="Screenshot 2026-04-01 152519" src="https://github.com/user-attachments/assets/4d08b045-18d7-45b5-91d3-89d3a53a125d" />
