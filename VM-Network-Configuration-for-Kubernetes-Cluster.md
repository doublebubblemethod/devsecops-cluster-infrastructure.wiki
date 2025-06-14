## This guide explains how to configure the VirtualBox networking for a Kubernetes cluster consisting of a control plane (master) and agent (worker) nodes. It enables inter-node communication and external internet access.

---

## Objectives

- Enable VM-to-VM communication over a **host-only network**
- Provide **internet access** to each VM

---

## 1. Create Host-Only Network for Node Communication

The host-only network enables internal communication between all nodes in the cluster. This creates vboxnet1 and assigns IPs in the 172.28.0.0/16 range:

`VBoxManage hostonlyif create`  
`VBoxManage hostonlyif ipconfig vboxnet1 --ip 172.28.0.1 --netmask 255.255.0.0`  

`VBoxManage dhcpserver add --ifname vboxnet1 \`  
  `--ip 172.28.0.2 --netmask 255.255.0.0 \`  
  `--lowerip 172.28.0.3 --upperip 172.28.255.254 \`  
  `--enable`  

## Configure NAT Network for Internet Access (Agent Nodes)
`VBoxManage natnetwork add --netname natnet2 --network "172.27.0.0/16" --enable`  
`VBoxManage natnetwork modify --netname natnet2 --dhcp on`  
`VBoxManage natnetwork start --netname natnet2`  

Attach agent VMs to NAT Network
`VBoxManage modifyvm _tools-cluster-agent-0_ --nic1 natnetwork --nat-network1 natnet2`  

Because it is NAT we need to config port-forwarding rules:
`VBoxManage natnetwork modify --netname natnet2 \`
  `--port-forward-4 "guestssh-agent0,tcp,127.0.0.1,2223,,22"`  

`VBoxManage natnetwork modify --netname natnet2 \`
  `--port-forward-4 "guestssh-agent1,tcp,127.0.0.1,2224,,22"`  

Now you can SSH into agent VMs like this:
`ssh -p 2223 <user>@localhost`  
`ssh -p 2224 <user>@localhost`  

## Bridged Network for Master Node
The NAT network was failing to provide internet to the master node, so i decided to configure a bridged adapter instead of using natnet2.

On host i listed all my networks: 
`nmcli connection show`  
I found my wifi and proceed:  
`sudo nmcli con mod "Bridged Connection" \`  
  `ipv4.addresses 192.168.1.100/24 \`   
  `ipv4.gateway 192.168.1.1 \`  
  `ipv4.dns "8.8.8.8 8.8.4.4" \`  
  `ipv4.method manual`  

sudo nmcli con up "Bridged Connection"  
_Replace the IP address, gateway, and DNS with values suitable for your local network._

Useful Commands (for both Hast and VMs:
`ip a` 
`ip route show default`  

## Final VM Network Layout

tools-master-0.cluster.com: 172.28.0.4/16 | 192.168.1.91/24 (Bridged) | Inter-node + Internet
tools-agent-0.cluster.com: 172.28.0.5/16 | 172.27.0.5/16 (NAT) | Inter-node + Internet
tools-agent-1.cluster.com: 172.28.0.6/16 | 172.27.0.6/16 (NAT) | Inter-node + Internet
