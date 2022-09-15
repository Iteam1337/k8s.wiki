This wiki documents how we use kubernetes at Iteam. Our main focus is to keep things simple and to use Swedish clouds such as [ElastX](https://ops.elastx.cloud/auth/login) and [SafeSpring](https://v2.dashboard.sto1.safedc.net/dashboard/auth/login).

## Terminology

We have chosen to use cloud providers that are based on OpenStack, therefore this guide is using terminology based on that. If you are familiar with OpenStack or AWS for example, you will feel right at home.

- **Instance:** a virtual machine
- **Image:** an operating system ready to be installed on an instance
- **Key pair:** certificate or ssh key
- **Security Group:** a set of network rules

## Setting up a new cluster

This guide assumes that you are at least familiar with kubernetes handy with a terminal window.

---

### 1. Check requirements

You will need at least a couple of linux instances (virtual or physical). The guide will assume you are using an OpenStack environment so you may need to read between the lines if you are using something else. We are using Ubuntu Server 22.04 (LTS) here but kubernetes and docker is available on most modern distributions.

Before you start, checkout the [network](https://github.com/Iteam1337/k8s/wiki/Network) page and create the security groups described there so they are available when you need them.

> NOTE: On SafeSpring you should only assign one network to each node. So pick _public_ when you assign a network to instances.

---

### 2. Setup the master instance

Setup a new instance and open the necessary ports. See the [instances documentation](https://github.com/Iteam1337/k8s/wiki/Instances#master-nodes) for details. Once it is up and running verify that you can access it via ssh.

---

### 3. Setup the kubernetes master node

Once the master instance is up and running, ssh into it and setup k3s. The following snippet is taken from the [k3s documentation](https://rancher.com/docs/k3s/latest/en/installation/install-options/).

```shell
ssh ubuntu@13.37.0.1 # Replace 13.37.0.1 with the correct IP
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--no-deploy traefik" sh -s -
```

Once k3s is running, verify the cluster by running some kubectl command on it. It should look something like this:

```shell
ubuntu@my-master-node:~$ sudo kubectl get node
NAME                 STATUS     ROLES                  AGE     VERSION
my-master-node       Ready      control-plane,master   5m      v1.23.6+k3s1
```

---

### 4. Create worker instance(s)

OpenStack supports running a script inside each node node that is created. This is called the customization script (or --user-data when running the CLI). According to the docs the script can be up to 16 kB so there is really room for doing a lot of stuff. We will scratch the surface a little by having our node(s) install k3s and join the kubernetes cluster.

- **K3S_URL** is the URL to the kubernetes API on a master node.
- **K3S_TOKEN** is found by running `ssh ubuntu@13.37.0.1 sudo cat /var/lib/rancher/k3s/server/node-token` where 13.37.0.1 is a master node.

Modify the variables and then enter the whole script as your customization script when creating the worker node(s). It is also fine if you ssh into each worker node once they are setup and run the script manually.

```shell
#!/bin/bash

curl -sfL https://get.k3s.io | K3S_URL=https://13.37.0.1:6443 K3S_TOKEN="K109bd91178d4de34b1b2cd8171e10344752b1be594af3772503a2cd8b4c4d11142::server:31baaa142225fd9330083e7121bd0119" sh -
sudo systemctl enable --now k3s-agent
```

See the [instances documentation](https://github.com/Iteam1337/k8s/wiki/Instances#worker-nodes) for details on how to configure the worker node(s).

---

### 5. Verify the cluster & access through CLI

Once the worker node(s) are up and running and they have run the customization script, or you have setup k3s manually, they should now have joined the cluster. You can verify this by runing `kubectl get node` on the master.

The example below shows a cluster with one master and three workers.

```shell
ubuntu@my-master-node:~$ sudo kubectl get node
NAME                 STATUS     ROLES                  AGE   VERSION
my-master-node       Ready      control-plane,master   10m   v1.23.6+k3s1
my-worker-node-1     Ready      <none>                 5m    v1.23.6+k3s1
my-worker-node-2     Ready      <none>                 5m    v1.23.6+k3s1
my-worker-node-3     Ready      <none>                 5m    v1.23.6+k3s1
```

If everything is working correctly you can now add the kube config on your your local machine. The config can be found by running `sudo cat /etc/rancher/k3s/k3s.yaml` on the master node. This can then be inserted as is (if your config file is empty) or in part if you need to patch it together with a previous config. The config should be at ´~/.kube/config` on your local machine.

### 6. Point the DNS to the worker IPs

For the domain name to resolve your services correctly you need to point your domain service (for example AWS' Route 53) to the IPs of your worker machines. Copy the IPv4 and IPv6 addresses and insert them there.

### 7. Change the host in web.yaml

Change the 'hosts'/'host' properties in [web.yaml](https://github.com/Iteam1337/k8s/blob/main/k8s/web.yaml) to your domain.

### 8. Setup certmanager & Longhorn & ngnix ingress & let's encrypt
If setting up a cluster for anyone external (not iteam) the email in [letsencrypt.yaml](https://github.com/Iteam1337/k8s/blob/main/k8s/letsencrypt.yaml) should be changed from registry@iteam.se to some other email where the client wants to receive notifications from let's encrypt. Then the listed services can be set up by running `skaffold run` in this repo. Thus running [skaffold.yaml](https://github.com/Iteam1337/k8s/blob/main/skaffold.yaml).

### 9. Remove local-path as default storage class
Since K3's is setting local-path as the default storage class you need to disable it as such, to let longhorn run as default. This can be done with the following command:
```
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'

# TODO: Find a way to disable local-path as default when setting up k3s
```



### 7. Verify that everything is installed correctly
Included in the skaffold file is starting a dummy hello-world container. It should now be running on (the root of) your domain. In the default case https://iteam.services.

### 8. (Optional) Prevent scheduling pods to master

To prevent master from getting overloaded with work, and thus not being able to fulfill its responsibility as "master", it is is preferred (but optional) to taint the master node - thus preventing any pods to be deployed there. This can be done with:
```
sudo kubectl taint node <your_master_node> node-role.kubernetes.io/master:NoSchedule
```

## References

- https://longhorn.io/docs/1.3.1/deploy/install/