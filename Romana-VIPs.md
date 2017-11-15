## Romana VIPs

Romana VIPs are IP Addresses managed by romana which act as external IPs from kubernetes point of view. They help in solving a specific problem with respect to exposing kubernetes Services to external world along with DNS information providing by corresponding romanaDNS module. RomanaIPs are generally selected from a similar CIDR as that of node IP address, thus making it easy for deployment, but not necessarily required. There are 2 modes of deploying romanaVIPs, first is by adding annotation to service yml in kubernetes with the specific IP required and second one with auto set to true and no IP address provided. (FYI in current release we support the former method)

### Example configuration and Yaml file.

In this example we configure an RomanaVIP (192.168.99.101) on the node for nginx service by adding the annotation `romanaip` to it as shown in the [file](files/nginx.yml), snippet of it is shown below:
```
...
kind: Service
metadata:
  name: nginx
  annotations:
    romanaip: '{"auto": false, "ip": "192.168.99.101"}'
...
```