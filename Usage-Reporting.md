Note: These instructions are written for CentOS 7.

* Install `epel-release`, `apache`, `mod_ssl`, `mod_wsgi`:
  ```
  yum install epel-release httpd mod_ssl
  ```
* Install `pip`:
  ```
  yum install python2-pip
  ```
* Install Openstack CLI client and Flash:
  ```
  pip install openstackclient flash
  ```
* Install the code in `usage` directory of the repository on the host.

* Copy and modify apache configuration file `usage/example_2site.conf` in `/etc/httpd/conf.d` on your host.

* Update `usage/openrc.json` with cloud admin credentials.

* Update the path names in `usage/util_v0/util.wsgi` and openrc.json path in `usage/util_v0/util.py`.

* Secure the usage reporting URL so it is accessible only to `federatedcloud.org`.