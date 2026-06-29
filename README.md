
# Steps to install HPA on cluster
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Edit the file
kubectl edit deployment metrics-server -n kube-system

# Find the container args and add:
---kubelet-insecure-tls
---kubelet-preferred-address-types=InternalIP

# restart the file
kubectl -n kube-system rollout restart deployment metrics-serven

# verify pods are running or not
kubectl.get pods -n kube-system (optional)

# to increase the load
kubectl run -i --tty load-generator --rm --image=busybox--/bin/sh
while true; do wget-q -o- http://apache-service.apache.svc.cluster.local; done




# To install VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-auto05.681er

# Deploy VPA components
./hack/vpa-up.sh

#Verify installation
kubectl get pods -n kube-system | grep vpa


