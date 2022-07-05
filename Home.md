This wiki documents how we use kubernetes at Iteam. Our main focus is to keep things simple and to use Swedish clouds.

## OpenStack

In our examples we are using Swedish clouds such as ElastX and SafeSpring. They are based on OpenStack, so we have chosen to use their terminology.

## Setting up a new cluster

### Requirements

You will need at least a couple of linux servers or the ability to create at least two virtual machines or instances. The guide will assume you are using an OpenStack environment so you may need to read between the lines if you are using something else. We are using Ubuntu Server 22.04 (LTS) but kubernetes and docker is available on most modern distributions.

This guide assumes that you are at least familiar with kubernetes and basic linux tools such as ssh.

Before you start, checkout the [network](https://github.com/Iteam1337/k8s/wiki/Network) page and create the security groups so they are available when you need them.

### Creating your master node

First of all, [create a new instance](https://github.com/Iteam1337/k8s/wiki/Instances#master-nodes) for the master node. Once it is up and running, ssh into it and setup k3s.
