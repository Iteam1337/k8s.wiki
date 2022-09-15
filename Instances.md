# Instances

A cluster needs at least one master node and at least one worker node. In OpenStack a virtual machine is called an `instance` so that is the term used below. Each node will be run on an instance of their own. Each node could be run on separate physical servers as well when not using OpenStack.

## Naming

It is always a good idea to name your instances so they give a hint of what their roles are. Naming is hard so here is an example for inspiration.

A cluster is created for a project called `kittens`. The master node is called `kittens-master` and the worker nodes are called `kittens-worker-1` and `-2`. There is also a worker node specifically used for machine learning called `kittens-worker-ml` and three workers that run a database cluster called `kittens-worker-db-1`, `-2` and `-3`.

---

## Nodes

### Master node(s)

The instance(s) running the master node(s) will only be tasked with orchestrating the kubernetes cluster. They should never be tasked to run applications pods and therefore do not require much in terms of cpu and memory. For a smaller cluster you will typically be fine with a single master.

**Example specs**

> 2 VCPU, 4 GB RAM, 100 GB storage, Ubuntu 22.04 (LTS)

#### Network

Assign the following [security groups](https://github.com/Iteam1337/k8s/wiki/Network): `Kubernetes`, `SSH`, `Public`.

And the `public` network.

### Worker node(s)

Your worker nodes will require a bit more resources since they will be tasked to run application containers. Configure and name them according to what they will be running. The below example is a typical configuration for a generic worker node.

**Example specs**

> 4 VCPU, 8 GB RAM, 100 GB storage, Ubuntu 22.04 (LTS)

The specs above are just an example for a typical worker node. Do not worry if you get it wrong because adding new nodes at a later time is very straightforward and you can have worker nodes with mixed specs for different applications in a single cluster.

#### Network

Assign the following [security groups](https://github.com/Iteam1337/k8s/wiki/Network): `SSH`, `Public`.

The reason why `Kubernetes` is not needed for the workers is because all Kubernetes communication should be routed through the master node. Thus exposing these ports for the worker nodes would be unnecessary.

## Dependencies

### If using longhorn

The nodes will need iscsid running so that the longhorn csi plugin works.

```shell
apt -y install iscsi
systemctl enable iscsid # Start iscsid on boot
systemctl start iscsid
```