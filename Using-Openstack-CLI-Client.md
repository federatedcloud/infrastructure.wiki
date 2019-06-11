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

See [Aristotle Docs wiki](https://github.com/federatedcloud/Aristotle-Docs/wiki/OpenStack-CLI).