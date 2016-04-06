# Roadmap for the Romana project

### 0.6 series

First ‘release’. Suitable for demos.
* Initial set of our micro services to implement essential system services: Auth, Tenant, Topology, IPAM
* Agents to automatically configure native L3 networking for endoints
* Smart IPAM for context aware IP addresses
* Deployment scripts create AWS clusters with Romana-enabled DevStack
* Helper scripts to create tenants and segments
* Auth service and auth framework in place to secure network requests

### 0.8.0

* Support for Kubernetes with support for experimental network policy objects
* CNI support
* Installer scripts now handle CentOS in addition to Ubuntu
* Deployment also on Vagrant
* Improved command line tools

### 1.0.0

* Support for dynamic resizing of clusters
* Automatic mapping of tenants from OpenStack and Kubernetes to Romana
* Setting of network policies via Romana command line tools
* Addition of new policy-manager service
* Stabilization of features

### Later
User/market feedback determines the order and priority of these items and will doubtlessly also dictate more items we can’t even think of at this point)
* Web-based UI
* Service insertion framework
* IPv6
* Ability to manage multiple Romana address spaces, possibly via VLANs
* Floating IPs
