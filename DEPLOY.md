# Deploy WebServer Flask lên Kubernetes (Cluster 2 Node)

Thực hành triển khai WebServer Flask (đã đóng gói Docker) lên hệ thống Kubernetes gồm 2 node (01 Master, 01 Worker) sử dụng kubeadm. WebServer hoạt động tại port 8080 và truy cập được từ mạng LAN trong Lab thông qua NodePort.

---

## Thực hiện

### Chuẩn bị (CHẠY TRÊN CẢ MASTER & WORKER)
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.ipv4.ip_forward=1
net.bridge.bridge-nf-call-ip6tables=1
EOF

sudo sysctl --system

sudo apt update
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

sudo apt install -y apt-transport-https ca-certificates curl
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl


#### Khởi tạo cluster (MASTER NODE)
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

##### Join worker (WORKER NODE)
sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

###### Deploy WebServer Flask
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: flask-web
  template:
    metadata:
      labels:
        app: flask-web
    spec:
      containers:
      - name: flask-web
        image: <dockerhub_username>/flask-web:1.0
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: flask-web-service
spec:
  type: NodePort
  selector:
    app: flask-web
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30080


kubectl apply -f deployment.yaml

# Kiểm tra & truy cập
kubectl get nodes
kubectl get pods -o wide
kubectl get svc

Truy cập từ LAN (IP worker ví dụ 192.168.1.101):

http://192.168.1.101:30080/
http://192.168.1.101:30080/param/1