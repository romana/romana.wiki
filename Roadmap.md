# Roadmap for the Romana project

### 0.6.0 (Done! January 2016)
First ‘release’. Suitable for demos.
* Deploy scripts create an AWS cluster with Romana-enabled Devstack.
* Initial versions of some micro-services, written in Go.
* Other micro-services still stubbed out (Auth, Tenant, Topology, etc.).
* No Auth implemented at this point.
* Static security rules suitable for small demos.

### 0.6.1 (middle of January 2016)
* Introduce versioning to the ‘romana’ and ‘networking-romana’ repos.
* Stretch goal: Implement cleanup after a guest instance has been deleted.

### 0.6.2 (end of January 2016)
* Provide helper scripts to create tenants and segments.
* Deployment scripts to support deployment on Vagrant.
* Deployment scripts to support deployment on physical machines.
* A “test-this” script for developers, so they can trigger Jenkins to build and push binaries for their version of the code, and then refer to those for a cluster deployment.

### 0.7.0 (end of February 2016)
* Deployment scripts for Kubernetes, similar to what we currently have for Devstack.
* Provide framework for command line tools. A few simple commands should be implemented as a sort of reference implementation. We do not need a full compliment of tools at this point, but need to establish some good patterns for how to write them. For example: Have a command to show full cluster status another to list all known tenants and segments. Also, see next item.
* Manage our own security and policy groups. Provide command line tools and API to view and edit those. Need to figure out: Where are those security rules managed and stored? Possibly the ‘route manager’, which might prompt us to rename that thing.
* Support for adding and removing of hosts from OpenStack or Kubernetes clusters. Need topology service for that.
* Timeout and retry for requests between micro services.

### 0.8.0 (March 10, 2016, or before KubeCon in London)
* Auth service and auth framework in place to secure network requests.
* Transaction support across operations involving multiple ones of our micro services. In our constraint environment a number of simplified assumptions can be made to arrive at an elegant solution for this.
* Support for tenant integration with OpenStack. And Kubernetes, if it would have tenants, need to research what’s best done here. Ideally, we’d have a command line tool, which could say: “Import all tenants from OpenStack cluster”, but also “create/edit/delete single tenant”.
* A few first command line tools demonstrating some simple service insertion features, simple PoC style, not fully done yet.

### 1.0.0 (April 24, 2016, or before OpenStack summit in Austin)
* Service insertion framework.
* Use/configure NAT gateways.


### Later (???)
User/market feedback determines the order and priority of these items and will doubtlessly also dictate more items we can’t even think of at this point)
* Web-based UI
* IPv6
* Ability to manage multiple Romana address spaces, possibly via VLANs
* Floating IPs
* Multi-hop routes managed across ToRs and other devices (possibly a partial commercial feature)
* Import of user accounts (we might have some of this in 0.7.0 already) (possibly a partial commercial feature)
* Detailed monitoring and alerting (possible commercial feature)
* Support for VM migration (possible commercial feature)
* Integration with enterprise DHCP service (possible commercial feature)
