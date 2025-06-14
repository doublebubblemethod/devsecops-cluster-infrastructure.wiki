## Server-side configuration

`sudo apt update`  
`sudo apt install nfs-kernel-server`  
`sudo mkdir -p /home/Ubuntu/data`  
`sudo chown nobody:nogroup /home/Ubuntu/data`  
`sudo chmod 777 /home/Ubuntu/data`  
Edit exports file: 
`sudo vim /etc/exports`  
Adding this line: `/home/Ubuntu/data  172.28.0.0/16(rw,sync,no_subtree_check)`  

`sudo exportfs -rav`
`sudo vim /etc/idmapd.conf` --> Domain = <yourdomain.com>
`sudo systemctl restart nfs-kernel-server`  
`sudo showmount -e localhost`  

get info about nfs version and port
I got nfs v4 port tcp/2049; the server ip is  192.168.1.179# 
`rpcinfo -p | grep nfs`  

## Client side configuration - my master node machine

`sudo apt update`  
`sudo apt install nfs-common`  
`sudo iptables -A INPUT -p tcp -s 192.168.1.179 --dport 2049 -j ACCEPT`  

Fundamental check:
`sudo mount -t nfs 192.168.1.179:/var/nfs/k8s /mnt`

After successful check, let's install NFS Subdir External Provisioner:  
`helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/`  
`kubectl create ns nfs-provisioner`  
`NFS_SERVER=192.168.1.179`  
`NFS_EXPORT_PATH=/var/nfs/k8s`  
`helm -n  nfs-provisioner install nfs-provisioner-01 nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \`  
    `--set nfs.server=$NFS_SERVER \`  
    `--set nfs.path=$NFS_EXPORT_PATH \`  
    `--set storageClass.defaultClass=true \`  
    `--set replicaCount=1 \`  
    `--set storageClass.name=nfs-01 \`  
   `--set storageClass.provisionerName=nfs-provisioner-01 `  