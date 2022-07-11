This wiki documents how we use kubernetes at Iteam. Our main focus is to keep things simple and to use Swedish clouds.

## OpenStack

In our examples we are using Swedish clouds such as [ElastX](https://ops.elastx.cloud/auth/login) and [SafeSpring](https://v2.dashboard.sto1.safedc.net/dashboard/auth/login). They are both based on OpenStack, so the guide is using their terminology.

## Setting up a new cluster

### Requirements

You will need at least a couple of linux servers or the ability to create at least two virtual machines or instances. The guide will assume you are using an OpenStack environment so you may need to read between the lines if you are using something else. We are using Ubuntu Server 22.04 (LTS) but kubernetes and docker is available on most modern distributions.

This guide assumes that you are at least familiar with kubernetes and basic linux tools such as ssh.

Before you start, checkout the [network](https://github.com/Iteam1337/k8s/wiki/Network) page and create the security groups so they are available when you need them.

### Creating your master node

The first step is [creating a new instance](https://github.com/Iteam1337/k8s/wiki/Instances#master-nodes) that will be the kubernetes master node. 

### Setup your kubernetes master

Once the master instance is up and running, ssh into it and setup k3s.

```shell
ssh ubuntu@13.37.0.1 # Replace 13.37.0.1 with the correct IP
curl -sfL https://get.k3s.io | sh - # https://k3s.io/
```

### Create worker node(s)

