# Cypress build process

## Setup a Cypress build host

*Internally we use a builder host which has all of the Chef and VMWare Workstation dependencies. This makes the build process faster and provides more resources for the build than most end-user workstations would. If you already have access to a host configured for Cypress builder then you can skip this step.*

*The builder host is based on a Ubuntu 18.04 Server LTS*

1. Install [VMware Workstation Pro for Linux](https://www.vmware.com/go/downloadworkstation). At the time of writing the stable version was Workstation 15.
2. Install [VMware ovftool](https://www.vmware.com/support/developer/ovf/) and ensure it is in your path.
3.
