+++
title = "使用 Kubeadm 更换 Kubernetes API Server 域名和端口"
author = ["kweizh"]
date = 2022-08-31
tags = ["Kubernetes", "kubeadm"]
categories = ["Tech"]
draft = true
+++

最近参与到 [Envd](https://github.com/tensorchord/envd) 的开发，一时兴起，装了一个 [Prow](https://github.com/kubernetes/test-infra/tree/master/prow) 用来跑自动化，当时没多想，就用了自己闲置的一个测试 Kubernetes 集群，一切问题都不大，直到需要分享 Kubeconfig，API 无法在机器外访问，就需要改域名和端口，没想到居然还是一个体力活。

<!--more-->

配置文件：

kubectl get cm -n kube-system kubeadm-config -oyaml > kubeadm-config.yaml

`--config /etc/kubernetes/kubeadm-config.yaml`

自签证书

注意：

1. api server 绑定的地址，域名，CIDR(calico), 端口
2. --config 指定 kubeadm config
3. CIDR 写在 kubeadm config 中，需要确认匹配

rm -r /etc/kubernetes/pki

修改 kubeadm config 中
1. certSANs，加入域名和 IP
2. controlPlaneEndpoint/apiEndpoint 域名和端口（会覆盖 bindPort，建议 bindPort 也修改了）

注意
1. `${IP}` 需要改成实际 IP
2. `${DOMAIN}` 需要改成目标域名，如 k8s.example.com
3. service-cidr 需要和 kubeadm config 配置中一致

``` shell
mv /etc/kubernetes/pki /etc/kubernetes/pki.bak
kubeadm init phase certs all --apiserver-advertise-address ${IP} --control-plane-endpoint ${DOMAIN} --service-cidr 10.233.0.0/16
```

配置文件

注意
1. `${IP}` 需要改成实际 IP
2. `${DOMAIN}` 需要改成目标域名，如 k8s.example.com
3. `${PORT}` 需要改成实际端口

``` shell
# backup
ls /etc/kubernetes/kubelet.conf /etc/kubernetes/scheduler.conf /etc/kubernetes/controller-manager.conf  /etc/kubernetes/admin.conf  | xargs -I{} mv {} {}.bak
# generate conf
kubeadm init phase kubeconfig all --apiserver-advertise-address ${IP} --control-plane-endpoint ${DOMAIN} --apiserver-bind-port ${PORT}
```

修改 apiserver

修改 /etc/kubernetes/manifests/kube-apiserver.yaml
1. secure-port

修改完成后，api server 的 pod 会自动重建，如果没有自动重建，考虑如下可能：

1. 使用的编辑器会自动使用临时文件（如 emacs）导致实际 kubelet 读取的文件没有改动，可以尝试使用 vim 修改
2. kubelet 由于配置改动，运行异常，可以尝试 `ps aux|grep kube-apiserver` 并 `kill` 掉该 pid，强制重启

必要的话，建议针对 kube-scheduler, kube-control-manager 做同样操作，重启一下。

kubelet

kubelet 的机制似乎有些差异，需要单独构建配置文件，

注意，`${NODE}` 需要改成节点名

``` shell
# 该文件为证书的软链，会自动生成
rm /var/lib/kubelet/pki/kubelet-client-current.pem
kubeadm kubeconfig user --org system:nodes --client-name system:node:${NODE} > kubelet.conf
mv kubelet.conf /etc/kubernetes/kubelet.conf
systemctl restart kubelet
```

kubeproxy

修改 apiserver 域名和端口

kubectl edit cm kube-proxy

kubernetes svc

``` shell
kubectl edit svc kubernetes
## 如果 ep 没自动改过来，有可能需要下面这个命令
# kubectl edit ep kubernetes
`
