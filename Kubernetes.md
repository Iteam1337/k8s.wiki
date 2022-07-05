# Kubernetes

This wiki documents how we use kubernetes at Iteam. Our main focus is to keep things simple and to use Swedish clouds.

## Preparing a new cluster

A cluster needs at least one master node and at least one worker node. Since we are focusing on using OpenStack based cloud services, each node is a virtual machine.

The master node(s) will only be in charge of orchestrating the kubernetes cluster so they require less resources than the worker nodes. The worker nodes will be running all the application containers so they will require enough CPU, RAM and storage to run your applications. Don't worry about this in the beginning, scaling your cluster and replacing worker nodes is super easy.

### Example cluster

1 master node:
> 2 VCPU
> 4 GB RAM
> 100 GB storage
> Ubuntu 22.04 (LTS)

3 worker nodes:
> 4 VCPU
> 8 GB RAM
> 100 GB storage
> Ubuntu 22.04 (LTS)

## Installing kubernetes

Once the nodes are up and running it is time to setup the kubernetes cluster.

TODO: k3s guide

TODO: microk8s guide