# Instances

A cluster needs at least one master node and at least one worker node. Since we are focusing on using OpenStack based cloud services, each node is a virtual machine. A virtual machine is called an instance in OpenStack.

## Master node(s)

The instance(s) running the master node(s) will only be tasked with orchestrating the kubernetes cluster. For a smaller cluster you will typically be fine with a single master.

**Example specs**

> 2 VCPU, 4 GB RAM, 100 GB storage, Ubuntu 22.04 (LTS)

### Network

Assign the following [security groups](https://github.com/Iteam1337/k8s/wiki/Network): `Kubernetes`, `SSH`, `Public`.

## Worker node(s)

Your worker nodes will require a bit more resources since they will be tasked to run application containers.

**Example specs**

> 4 VCPU, 8 GB RAM, 100 GB storage, Ubuntu 22.04 (LTS)

The specs above are just an example for a typical worker node. Do not worry if you get it wrong because adding new nodes at a later time is very straightforward and you can have worker nodes with mixed specs for different applications in a single cluster.

### Network

Assign the following [security groups](https://github.com/Iteam1337/k8s/wiki/Network): `SSH`, `Public`.

## Settings

- TODO: Naming
- TODO: Security groups
- TODO: Networking
- TODO: Customization script
