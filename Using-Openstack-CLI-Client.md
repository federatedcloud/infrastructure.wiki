Openstack CLI client does not support Globus Single Sign On. To access your account on a federated cloud site:

1. [Request the admin of the cloud site](mailto:help@federatedcloud.org) to set a temporary password on your account. Please specify the cloud site in your request.

1. Log into the web console for the cloud using Globus Single Sign On.

1. Change your password using the temporary password from the cloud admin.
![](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Openstack%20Change%20Password.png)

1. Under Project -> API Access, download "Openstack RC File (Identity API v3)" as shown.
![](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Openstack%20Download%20RC%20File.png)

1. Optionally modify OS_PASSWORD environment variable in the OpenRC file. Otherwise you will be prompted for the password every time the RC file is sourced.