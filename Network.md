The safest way to do networking is to deny all traffic by default and only allow intended traffic. This is usually how things work in the clouds where you need to specify rules inside security groups that you assign to instances.

Make sure you have the following security groups setup and assigned to your instances.

## Security Groups

### Kubernetes

> 6443, 10250 TCP

The worker nodes communicate with the master node over TCP. When using k3s the port number is 6443, so you need to allow traffic between your instances on this port. If you also intend to use kubectl from another device outside of the cloud host you will need to open this port externally as well. It is recommended that you only allow traffic from your own IP.

Port 10250 is used by Kubelet healthcheck.

### SSH

> 22 TCP

It is recommended you only allow SSH traffic from known IP addresses. In addition SSH should be setup with `PasswordAuthentication no`.

### Public

> 80, 443 TCP

These ports can be opened to allow traffic from anywhere.
