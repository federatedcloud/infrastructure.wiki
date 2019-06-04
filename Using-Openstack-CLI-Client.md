<h1>Admin Documentation</h1>

When a user requests access via Openstack CLI client,

1. Find the IDs of the user and each project to which the user wish to access using Openstack CLI client.

1. Set a temporary password for the user. `<user id>` is the ID of the Openstack user:
    ```
    openstack user set --password <temporary password> <user ID>
    ```

1. Email the temporary password to the user.

1. Make the user a member of the project. `<user id>` is the ID of the Openstack user. `<project id>` is the ID of the Openstack project.
    ```
    openstack role add --user <user ID> --project <project ID> _member_
    ```

<h1>User Documentation</h1>

Openstack CLI client does not support Globus Single Sign On. To access your account on a federated cloud site:

1. [Request the admin of the cloud site](mailto:help@federatedcloud.org) to set a temporary password on your account. Please specify the cloud site in your request.

1. Log into the web console for the cloud using Globus Single Sign On.

1. Change your password using the temporary password from the cloud admin.
![](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Openstack%20Change%20Password.png)

1. Under Project -> API Access, download "Openstack RC File (Identity API v3)" as shown.
![](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Openstack%20Download%20RC%20File.png)

1. Optionally modify OS_PASSWORD environment variable in the OpenRC file. Otherwise you will be prompted for the password every time the RC file is sourced.