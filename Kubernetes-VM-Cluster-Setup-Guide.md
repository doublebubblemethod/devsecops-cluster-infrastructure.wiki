### This guide documents the step-by-step process to set up a Kubernetes cluster with a master (control plane) and worker (slave) nodes on VMs. It includes cluster initialization, node join commands, troubleshooting, and useful utilities.

## Config on each node:
`sudo hostnamectl set-hostname tools-<node name>.cluster.com`   
Add local DNS domain name for out master node: 
`sudo vim /etc/hosts`  
add the line:
`172.28.0.4 tools-main.cluster.com`

On master node:
`sudo iptables -A INPUT -p tcp --dport 6443 -j ACCEPT`   
`sudo iptables -A INPUT -p tcp --dport 2379:2380 -j ACCEPT`  
`sudo iptables -A INPUT -p tcp --dport 10250 -j ACCEPT`  
`sudo iptables -A INPUT -p tcp --dport 10251 -j ACCEPT`  
`sudo iptables -A INPUT -p tcp --dport 10252 -j ACCEPT`   

On agent nodes:
`sudo iptables -A INPUT -p tcp --dport 10250 -j ACCEPT `  
`sudo iptables -A INPUT -p tcp --dport 10256 -j ACCEPT`  
`sudo iptables -A INPUT -p tcp --dport 30000:32767 -j ACCEPT`  

On all machines for MetalLB:
`sudo iptables -A INPUT -p udp --dport 7946 -j ACCEPT`  
`sudo iptables -A INPUT -p tcp --dport 7946 -j ACCEPT`  

Then on all machines do:
`sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null`  

And check if appropriate ports are open: 
`ss -lntu | grep -E '2379|2380|4240|6443|8472|9090'`   

## Initialize the Kubernetes Control Plane (Master)

Run this command on the master node to initialize the cluster with your network CIDR (Cilium CNI uses 10.0.0.0/8 by default), control plane endpoint, API server address, and to upload certificates:

`sudo kubeadm init --pod-network-cidr 10.0.0.0/8 \`  
  `--control-plane-endpoint tools-main.cluster.com:6443 \`  
  `--apiserver-advertise-address=172.28.0.4 \`  
  `--upload-certs --v=5  `  

Configure kubectl for the Master Node  
`mkdir -p $HOME/.kube`   
`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`   
`sudo chown $(id -u):$(id -g) $HOME/.kube/config`  
`export KUBECONFIG=$HOME/.kube/config`  

 Install Cilium CNI Network Plugin on Master  
`cilium install --version 1.17.4 --set=ipam.operator.clusterPoolIPv4PodCIDRList="10.42.0.0/16"`    

Join Worker Nodes (Slaves)   
sudo kubeadm join tools-main.cluster.com:6443 --token <generated token> \  
  --discovery-token-ca-cert-hash sha256:<your generated secret hash>   

Set up kubectl on the worker node:  
`sudo mkdir -p $HOME/.kube`  
`sudo chmod -R 775 $HOME/.kube`  
`sudo cp -p /etc/kubernetes/kubelet.conf $HOME/.kube`  
`sudo chmod 775 $HOME/.kube/kubelet.conf`  

_Note: If you encounter connectivity issues, copy the $HOME/.kube/config file from the master node to the worker node and set proper permissions:_
`sudo vim $HOME/.kube/config <Paste the master's config here> `  
`sudo chmod 775 $HOME/.kube/config`

Set Internal Node IP Address (on each node)
To avoid kubelet issues with multiple network interfaces, specify the internal IP address in kubelet configuration:  
`sudo nano /etc/default/kubelet`   
`KUBELET_EXTRA_ARGS="--node-ip=<node's ip>"`  
`sudo systemctl daemon-reload`  
`sudo systemctl restart kubelet`   

Verify the kubelet is using the correct argument:    
`ps aux | grep kubelet`  

## MetalLB Configuration for Load Balancing
Check if tehre is any diff:  
`kubectl get configmap kube-proxy -n kube-system -o yaml | \`
`sed -e "s/strictARP: false/strictARP: true/" | \`
`kubectl diff -f - -n kube-system`  
Apply changes:  
`kubectl get configmap kube-proxy -n kube-system -o yaml | \`
`sed -e "s/strictARP: false/strictARP: true/" | \`
`kubectl apply -f - -n kube-system`  

Install the latest MetalLB release:  
`MetalLB_RTAG=$(curl -s https://api.github.com/repos/metallb/metallb/releases/latest | grep tag_name | cut -d '"' -f 4 | sed 's/v//')
echo $MetalLB_RTAG
wget https://raw.githubusercontent.com/metallb/metallb/v$MetalLB_RTAG/config/manifests/metallb-native.yaml
kubectl apply -f metallb-native.yaml`  

Check MetalLB resources:  
`kubectl get ipaddresspools.metallb.io -n metallb-system`  
`kubectl get l2advertisements.metallb.io -n metallb-system`  

## Troubleshooting
If you need to tear down the cluster on the master:  
`sudo kubeadm reset --force`  
`sudo rm -rf /etc/kubernetes $HOME/.kube`  
`sudo iptables -F`  
`sudo iptables -t nat -F`  
`sudo iptables -t mangle -F`  
`sudo iptables -X`  
On worker nodes, just run:
`sudo kubeadm reset`  

 
