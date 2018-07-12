# Non-federated Users
This diagram depicts how local users outside the Aristotle federation can log into the Openstack cloud using a LDAP-integrated Openstack user domain:

![Non-Federated User Login](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Local%20User%20Login.jpg)

See the `Integrate Idendity back end with LDAP` section of [this page](https://docs.openstack.org/keystone/pike/admin/identity-integrate-with-ldap.html) for instructions for setting up an LDAP-integrated domain in Openstack.

# Federated Login

To enable users from Aristotle federation to access the cloud, we need to:

1. Authenticate users using Globus Auth, and
1. Grant access according to the authenticated identity

## Authentication


## Identity Management
There are 2 options for enabling Aristotle 

## Option 1: Integrate with Backend Directory

![Integrate with Backend Directory](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Federated%20Login%20Backend%20Directory%20Integration.jpg)

## Option 2: Integrate with Cloud Only

![Integrate with Cloud Only](https://github.com/federatedcloud/infrastructure/blob/master/wiki/diagrams/Federated%20Login%20Cloud%20Only.jpg)